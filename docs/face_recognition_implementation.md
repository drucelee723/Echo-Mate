# Echo-Mate 人脸识别功能实现文档

## 目录
1. [概述](#概述)
2. [技术栈](#技术栈)
3. [系统架构](#系统架构)
4. [核心模块实现](#核心模块实现)
5. [问题排查与解决方案](#问题排查与解决方案)
6. [后续优化建议](#后续优化建议)

---

## 1. 概述

Echo-Mate 人脸识别功能是一个运行在 Rockchip RV1106 嵌入式平台上的人脸检测与识别系统。该系统提供了完整的用户界面，支持人脸注册、识别和管理功能。

### 主要功能
- **人脸检测**: 使用 RetinaFace 模型进行实时人脸检测
- **人脸注册**: 通过键盘输入姓名，保存人脸特征到本地数据库
- **人脸识别**: 实时识别已注册的人脸并显示对应姓名
- **人脸管理**: 查看和删除已注册的人脸数据

### 系统要求
- 平台: Rockchip RV1106 (ARM Cortex-A7)
- 显示: 320x240 LCD 屏幕
- 摄像头: 支持 UYVY 格式的摄像头 (如 /dev/video11)
- 内存: 约 20MB RAM 用于模型和帧缓冲

---

## 2. 技术栈

### 2.1 模型

| 模型 | 用途 | 输入尺寸 | 输出 |
|------|------|----------|------|
| **RetinaFace** | 人脸检测 | 640x640 RGB | 人脸边界框 + 5个关键点 |
| MobileFaceNet | (预留) 人脸特征提取 | 112x112 RGB | 128维特征向量 |

> **注意**: 当前版本使用简化的人脸匹配算法（64x64 灰度图哈希），MobileFaceNet 模型已预留但未启用。

### 2.2 软件库

| 库 | 版本/说明 | 用途 |
|-----|----------|------|
| **RKNN SDK** | Rockchip NPU 推理框架 | 模型推理加速 |
| **OpenCV-Mobile** | 嵌入式优化版 OpenCV | 图像处理、摄像头采集 |
| **LVGL** | v8.x | 嵌入式 GUI 框架 |
| **pthread** | POSIX 线程 | 多线程摄像头采集 |

### 2.3 文件结构

```
Demo/
├── face_recognition_demo/
│   └── cpp/
│       ├── face_recognition_c_interface.h/cc  # C接口封装
│       ├── retinaface.h/cc                    # RetinaFace 模型封装
│       ├── mobilefacenet.h/cc                 # MobileFaceNet (预留)
│       └── rknn_box_priors.h                  # Anchor boxes 定义
│
├── DeskBot_demo/
│   └── gui_app/pages/ui_FaceRegPage/
│       ├── ui_FaceRegPage.h                   # UI 页面头文件
│       └── ui_FaceRegPage.c                   # UI 页面实现
│
└── rkmpi_demos/example/luckfox_pico_rtsp_retinaface/
    └── model/
        └── retinaface.rknn                    # RetinaFace 模型文件
```

---

## 3. 系统架构

### 3.1 整体流程图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Echo-Mate 人脸识别系统                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐              │
│  │   摄像头采集   │───▶│  图像预处理   │───▶│  RetinaFace  │              │
│  │  (UYVY格式)   │    │ (缩放/BGR转换)│    │   (NPU推理)   │              │
│  └──────────────┘    └──────────────┘    └──────────────┘              │
│                                                   │                     │
│                                                   ▼                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐              │
│  │   LVGL UI    │◀───│  结果绘制     │◀───│  人脸坐标+    │              │
│  │   显示输出    │    │ (矩形框/BGR565)│    │  关键点       │              │
│  └──────────────┘    └──────────────┘    └──────────────┘              │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                           功能模块                                       │
│                                                                         │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐            │
│  │   识别模式      │  │   注册模式      │  │   管理模式      │            │
│  │  实时检测+匹配   │  │  输入姓名+保存  │  │  查看+删除人脸  │            │
│  └────────────────┘  └────────────────┘  └────────────────┘            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 模块交互图

```
┌───────────────────────────────────────────────────────────────────┐
│                        UI Layer (LVGL)                             │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  ui_FaceRegPage.c                                           │  │
│  │  - timer_frame_cb() ────────────────────────────────┐      │  │
│  │  - 100ms 定时器更新画面                              │      │  │
│  │  - 调用 C Interface API                              ▼      │  │
│  └─────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌───────────────────────────────────────────────────────────────────┐
│                    C Interface Layer                               │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  face_recognition_c_interface.cc                            │  │
│  │                                                             │  │
│  │  API:                                                       │  │
│  │  - face_recognition_init()      // 初始化模型              │  │
│  │  - start_face_enrollment()      // 启动摄像头线程          │  │
│  │  - stop_face_enrollment()       // 停止摄像头线程          │  │
│  │  - face_enrollment_get_frame()  // 获取当前帧              │  │
│  │  - face_enrollment_get_detection() // 获取检测结果         │  │
│  │  - face_enrollment_save()       // 保存人脸到数据库        │  │
│  │  - face_recognize()             // 识别当前人脸            │  │
│  │  - face_database_*()            // 数据库管理              │  │
│  │                                                             │  │
│  └─────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌─────────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   Camera Thread     │ │   RetinaFace    │ │   Face Database │
│  ┌───────────────┐  │ │  ┌───────────┐  │ │  ┌───────────┐  │
│  │ _camera_loop  │  │ │  │ inference │  │ │  │ Binary    │  │
│  │               │  │ │  │ _retinaface│ │ │  │ File      │  │
│  │ OpenCV        │──┼─┼─▶│ _model()  │──┼─┼─▶│ Storage   │  │
│  │ VideoCapture  │  │ │  └───────────┘  │ │  └───────────┘  │
│  │               │  │ │                 │ │                 │
│  │ BGR processing│  │ │  RKNN NPU      │ │  50 faces max   │
│  │ BGR565 output │  │ │  640x640 input │ │  64x64 hash     │
│  └───────────────┘  │ └─────────────────┘ └─────────────────┘
└─────────────────────┘
```

---

## 4. 核心模块实现

### 4.1 RetinaFace 模型推理

RetinaFace 是一个高性能人脸检测模型，支持检测人脸边界框和5个关键点。

#### 模型参数
```c
// retinaface.cc
#define RETINAFACE_CONF_THRESH 0.5f   // 置信度阈值
#define RETINAFACE_NMS_THRESH  0.2f   // NMS 阈值
#define MAX_DETECTIONS         100    // 最大检测数

static const float VARIANCES[2] = {0.1f, 0.2f};  // 边界框解码方差
```

#### 输出张量
| 输出 | 形状 | 类型 | 说明 |
|------|------|------|------|
| location | [16800, 4] | INT8 | 边界框偏移量 |
| scores | [16800, 2] | INT8 | 背景/人脸得分 |
| landms | [16800, 10] | INT8 | 5个关键点坐标 |

#### Anchor Boxes 解码
```c
// 使用 16800 个预设 anchor boxes
const float (*prior_ptr)[4] = BOX_PRIORS_640;  // [cx, cy, w, h] 归一化坐标

// 边界框解码公式
float box_x = deqnt(bbox[0]) * 0.1 * prior_w + prior_cx;  // 中心x
float box_y = deqnt(bbox[1]) * 0.1 * prior_h + prior_cy;  // 中心y
float box_w = expf(deqnt(bbox[2]) * 0.2) * prior_w;       // 宽度
float box_h = expf(deqnt(bbox[3]) * 0.2) * prior_h;       // 高度
```

### 4.2 摄像头采集线程

```c
// face_recognition_c_interface.cc

static void* _camera_loop(void* arg) {
    // 1. 初始化 Mat 缓冲
    cv::Mat bgr(disp_height, disp_width, CV_8UC3);
    cv::Mat disp_out(DISP_OUT_HEIGHT, DISP_OUT_WIDTH, CV_16UC1);
    cv::Mat model_input(model_height, model_width, CV_8UC3, 
                        retinaface_ctx.input_mems[0]->virt_addr);
    
    // 2. 打开摄像头
    cv::VideoCapture cap;
    cap.set(cv::CAP_PROP_FRAME_WIDTH, 640);
    cap.set(cv::CAP_PROP_FRAME_HEIGHT, 480);
    cap.open(0);
    
    // 3. 主循环
    while (!camera_stop) {
        // 采集帧
        cap >> bgr;
        
        // 缩放到模型输入尺寸
        cv::resize(bgr, model_input, cv::Size(640, 640));
        
        // RKNN 推理
        inference_retinaface_model(&retinaface_ctx, &results);
        
        // 绘制检测结果
        if (results.count > 0) {
            cv::rectangle(draw_bgr, ...);
            current_face_crop = bgr(rect).clone();  // 保存人脸裁剪
        }
        
        // 输出到显示缓冲 (关键: 先缩放再转换)
        cv::resize(draw_bgr, draw_bgr, cv::Size(200, 120));
        cv::cvtColor(draw_bgr, disp_out, cv::COLOR_BGR2BGR565);
        memcpy(frame_buffer, disp_out.data, ...);
    }
    
    cap.release();
    return NULL;
}
```

### 4.3 人脸匹配算法

当前使用简化的人脸匹配算法，基于 64x64 灰度图哈希：

```c
#define FACE_IMG_SIZE 64

static void compute_face_hash(const cv::Mat& face, uint8_t* hash_out) {
    cv::Mat gray, resized;
    cv::cvtColor(face, gray, cv::COLOR_BGR2GRAY);
    cv::resize(gray, resized, cv::Size(FACE_IMG_SIZE, FACE_IMG_SIZE));
    memcpy(hash_out, resized.data, FACE_IMG_SIZE * FACE_IMG_SIZE);
}

static float compare_face_hashes(const uint8_t* hash1, const uint8_t* hash2) {
    int match = 0;
    int total = FACE_IMG_SIZE * FACE_IMG_SIZE;
    
    for (int i = 0; i < total; i++) {
        if (abs(hash1[i] - hash2[i]) < 30) {  // 阈值 30
            match++;
        }
    }
    return (float)match / total;  // 返回相似度 0-1
}
```

### 4.4 LVGL UI 页面

```c
// ui_FaceRegPage.c

// 三个视图模式
typedef enum {
    VIEW_RECOGNIZE,  // 识别模式
    VIEW_ENROLL,     // 注册模式
    VIEW_MANAGE      // 管理模式
} view_mode_t;

// 帧更新定时器 (100ms)
static void timer_frame_cb(lv_timer_t* timer) {
    if (current_view == VIEW_RECOGNIZE) {
        // 获取帧并更新显示
        face_enrollment_get_frame((uint8_t*)img_dsc.data);
        lv_img_set_src(recog_cam_img, &img_dsc);
        
        // 检测人脸并识别
        if (face_enrollment_get_detection(&result) > 0) {
            // 每 10 帧进行一次识别
            if (recog_counter++ >= 10) {
                face_recognize(recog_name, ...);
                // 显示识别结果
            }
        }
    } else if (current_view == VIEW_ENROLL) {
        // 更新注册界面
        face_detected = (face_enrollment_get_detection(&result) > 0);
        update_button_states();  // 启用/禁用注册按钮
    }
}
```

---

## 5. 问题排查与解决方案

### 5.1 问题1: 画面显示异常（绿色/蓝色噪点）

#### 现象
画面出现大量绿色和蓝色小点，物体边缘尤其明显。

#### 原因分析
```c
// 错误的代码顺序
cv::cvtColor(draw_bgr, disp, cv::COLOR_BGR2BGR565);  // 先转换
cv::resize(disp, disp_out, cv::Size(200, 120), ...); // 后缩放
```

BGR565 是 16 位打包格式（5位R + 6位G + 5位B），使用双线性插值（INTER_LINEAR）对打包数据进行缩放时，插值操作会跨越颜色通道的位边界，导致颜色数据错乱。

#### 解决方案
```c
// 正确的代码顺序
cv::resize(draw_bgr, draw_bgr, cv::Size(200, 120), ...);  // 先缩放 (BGR格式)
cv::cvtColor(draw_bgr, disp_out, cv::COLOR_BGR2BGR565);   // 后转换
```

### 5.2 问题2: 人脸检测始终返回结果（无人脸时误检）

#### 现象
即使画面中没有人脸，系统也显示 "Face detected"，置信度分数异常高（30-60）。

#### 原因分析
模型输出类型是 `RKNN_TENSOR_INT8`（type=2），但代码使用 `uint8_t*` 读取数据：
```c
// 错误的代码
uint8_t* score_u8 = (uint8_t*)ctx->output_mems[1]->virt_addr;
float score = ((float)score_u8[i] - zp) * scale;
// 原始字节 243 → uint8_t: 243 → score ≈ 60 (错误)
```

#### 解决方案
```c
// 正确的代码
int8_t* score_i8 = (int8_t*)ctx->output_mems[1]->virt_addr;
float score = ((float)score_i8[i] - zp) * scale;
// 原始字节 243 → int8_t: -13 → score ≈ -2.7 (正确，会被过滤)
```

### 5.3 问题3: 边界框坐标为 -inf/inf

#### 现象
检测到的人脸边界框坐标显示为 `-inf` 和 `inf`。

#### 原因分析
错误的 uint8 读取导致 bbox 偏移量计算错误，`expf()` 函数对大正数产生溢出：
```c
float box_w = expf(deqnt(bbox[2]) * 0.2) * prior_w;
// 如果 deqnt 返回错误的大正数，expf 会溢出为 inf
```

#### 解决方案
同问题2，使用正确的 `int8_t` 类型读取后解决。

### 5.4 问题4: 注册界面卡死

#### 现象
切换到注册界面后画面卡住，一直显示 "No face"。

#### 原因分析
逻辑错误导致死锁：
```c
// 错误的逻辑
if (face_enrollment_get_detection(&result) > 0) {
    enrollment_active = true;
} else {
    enrollment_active = false;  // 无人脸时设为 false
}

if (enrollment_active && img_dsc.data) {  // enrollment_active 为 false 时不执行
    // 帧更新代码永远不会执行！
}
```

#### 解决方案
分离两个状态变量：
```c
static bool enrollment_active = true;   // 摄像头是否运行（始终为 true）
static bool face_detected = false;       // 当前是否检测到人脸

// 帧更新始终执行
if (img_dsc.data) {
    face_enrollment_get_frame(...);
    face_detected = (face_enrollment_get_detection(&result) > 0);
    update_button_states();  // 根据 face_detected 更新按钮状态
}
```

### 5.5 问题5: 段错误（Segmentation Fault）

#### 现象
退出人脸识别页面或从 YOLO 切换到人脸识别时崩溃。

#### 原因分析
1. UI 的定时器回调在摄像头线程停止过程中仍在访问帧数据
2. YOLO 和人脸识别共享摄像头资源，切换时未正确释放

#### 解决方案
```c
void ui_FaceRegPage_deinit(void) {
    // 1. 先停止定时器
    if (frame_timer) {
        lv_timer_pause(frame_timer);
        lv_timer_delete(frame_timer);
        frame_timer = NULL;
    }

    // 2. 再停止摄像头
    if (enrollment_active) {
        enrollment_active = false;
        stop_face_enrollment();
    }
}
```

### 5.6 问题6: 重新进入页面画面卡住

#### 现象
首次进入人脸识别页面正常，右滑退出后再次进入，画面卡住不动，LVGL 报错：
```
[Warn] lv_draw_image: Couldn't get info about the image lv_draw_image.c:109
```

#### 原因分析
初始化逻辑问题：
```c
// 错误的逻辑
if (!face_initialized) {
    face_recognition_init(...);      // 初始化模型
    face_initialized = true;
    start_face_enrollment();         // 启动摄像头
    enrollment_active = true;
}
```

问题流程：
1. **首次进入**: `face_initialized = false` → 执行整个 if 块 → 摄像头启动成功
2. **退出页面**: 摄像头停止 (`stop_face_enrollment()`)，但 `face_initialized` 仍为 `true`
3. **再次进入**: `face_initialized = true` → 跳过整个 if 块 → **摄像头未启动！**
4. **结果**: 帧缓冲没有数据，LVGL 无法获取图像信息

#### 解决方案
将模型初始化和摄像头启动分离：

```c
// 正确的逻辑：分离模型初始化和摄像头启动

// 1. 模型初始化 - 只执行一次
if (!face_initialized) {
    if (face_recognition_init(...) == 0) {
        face_initialized = true;
    } else {
        lv_label_set_text(status_label, "Init failed");
    }
}

// 2. 摄像头启动 - 每次进入页面都执行
if (face_initialized) {
    start_face_enrollment();
    enrollment_active = true;
    face_detected = false;
    lv_label_set_text(status_label, "Ready");
}
```

关键点：
- `face_initialized` 表示模型是否加载（只需一次）
- `start_face_enrollment()` 表示启动摄像头线程（每次进入都要执行）
- `stop_face_enrollment()` 在 `deinit` 中调用（每次退出都要执行）

#### 相关日志分析
```
[DEBUG] Camera loop exiting, releasing camera...
[DEBUG] Camera released, thread exiting     // 摄像头正常退出
[Warn] lv_draw_image: Couldn't get info...  // LVGL 无法获取图像数据
```
日志表明摄像头线程正常退出，但重新进入时未启动。

---

## 6. 后续优化建议

### 6.1 提高识别准确度

#### 方案A: 启用 MobileFaceNet 特征提取

当前使用简化的人脸哈希匹配，准确度有限。应启用 MobileFaceNet 提取 128 维特征向量：

```c
// 1. 在初始化时加载 MobileFaceNet 模型
if (init_mobilefacenet_model(mobilefacenet_path, &mobilefacenet_ctx) != 0) {
    printf("MobileFaceNet init failed\n");
}

// 2. 保存人脸时提取特征
int face_enrollment_save(const char* name) {
    // 将人脸裁剪缩放到 112x112
    cv::Mat face_input;
    cv::resize(current_face_crop, face_input, cv::Size(112, 112));
    
    // 提取 128 维特征
    float features[128];
    inference_mobilefacenet_model(&mobilefacenet_ctx, face_input, features);
    
    // 保存特征到数据库
    memcpy(face_database[face_count].feature, features, sizeof(float) * 128);
}

// 3. 识别时计算余弦相似度
float cosine_similarity(float* f1, float* f2, int dim) {
    float dot = 0, norm1 = 0, norm2 = 0;
    for (int i = 0; i < dim; i++) {
        dot += f1[i] * f2[i];
        norm1 += f1[i] * f1[i];
        norm2 += f2[i] * f2[i];
    }
    return dot / (sqrtf(norm1) * sqrtf(norm2));
}
```

#### 方案B: 增加人脸质量检测

注册前检测人脸质量，过滤模糊、侧脸、遮挡的情况：

```c
// 检测人脸模糊度 (Laplacian 方差)
float check_blur(const cv::Mat& face) {
    cv::Mat gray, laplacian;
    cv::cvtColor(face, gray, cv::COLOR_BGR2GRAY);
    cv::Laplacian(gray, laplacian, CV_64F);
    
    cv::Scalar mean, stddev;
    cv::meanStdDev(laplacian, mean, stddev);
    return stddev.val[0] * stddev.val[0];  // 方差越大越清晰
}

// 检测人脸大小
bool check_face_size(const face_detect_result_t* result) {
    float width = result->x2 - result->x1;
    float height = result->y2 - result->y1;
    return (width > 80 && height > 80);  // 最小人脸尺寸
}
```

### 6.2 性能优化

#### 使用 RKMPI 替代 OpenCV VideoCapture
RKMPI 是 Rockchip 原生多媒体框架，性能更好：

```c
// 使用 VI 组件直接获取 YUV 数据
RK_MPI_VI_GetChnFrame(0, 0, &stViFrame, -1);
void *vi_data = RK_MPI_MB_Handle2VirAddr(stViFrame.stVFrame.pMbBlk);

// YUV420sp -> BGR 转换
cv::Mat yuv420sp(height + height/2, width, CV_8UC1, vi_data);
cv::cvtColor(yuv420sp, bgr, cv::COLOR_YUV420sp2BGR);
```

#### 使用 RGA 进行硬件缩放
```c
// RGA 硬件加速缩放
rga_buffer_t src, dst;
im_rect src_rect, dst_rect;
// ... 配置 buffer ...
imresize(src, dst);  // 硬件加速
```

### 6.3 功能增强

#### 活体检测
防止照片攻击：
```c
// 使用眨眼检测或红外摄像头
bool liveness_check(const cv::Mat& face, const float* landmarks) {
    // 检查眼睛纵横比 (Eye Aspect Ratio)
    float ear = calculate_ear(landmarks);
    // 多帧检测眨眼动作
}
```

#### 多人脸同时识别
```c
// 修改结果显示支持多人
for (int i = 0; i < results.count && i < 5; i++) {
    char name[64];
    recognize_single_face(&results.results[i], name);
    draw_name_label(frame, &results.results[i], name);
}
```

### 6.4 数据库优化

#### 使用 SQLite 替代二进制文件
```c
#include <sqlite3.h>

// 创建数据库
CREATE TABLE faces (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    feature BLOB NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

// 查询
SELECT name FROM faces WHERE id = ?;

// 添加
INSERT INTO faces (name, feature) VALUES (?, ?);
```

---

## 附录

### A. 编译和部署

```bash
# 编译 (ARM 交叉编译)
cd Demo/DeskBot_demo
mkdir -p build && cd build
cmake .. -DTARGET_ARM=ON
make -j$(nproc)

# 部署
cp -r bin/* /path/to/device/

# 运行
./main
```

### B. 模型文件

| 文件 | 位置 | 大小 |
|------|------|------|
| retinaface.rknn | `./model/retinaface.rknn` | ~1.5MB |
| mobilefacenet.rknn | (预留) | ~2MB |

### C. API 参考

```c
// 初始化
int face_recognition_init(const char* retinaface_path, 
                          const char* mobilefacenet_path);

// 摄像头控制
int start_face_enrollment(void);
void stop_face_enrollment(void);

// 帧和检测
void face_enrollment_get_frame(uint8_t* buffer);
int face_enrollment_get_detection(face_detect_result_t* result);

// 注册和识别
int face_enrollment_save(const char* name);
int face_recognize(char* name_out, int name_out_size, float* similarity);

// 数据库
int face_database_save(const char* db_path);
int face_database_load(const char* db_path);
int face_database_get_count(void);
int face_database_delete_face(const char* name);
```

---

**文档版本**: 1.0  
**最后更新**: 2026-02-20  
**作者**: Echo-Mate 开发团队
