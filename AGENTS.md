# AGENTS.md - Echo-Mate Project Guidelines

This document provides coding guidelines for AI agents working on the Echo-Mate embedded robot project.

## Project Overview

Echo-Mate is an AI desktop robot based on Rockchip RV1106, featuring:
- LVGL-based UI system
- AI voice assistant (client/server architecture)
- YOLOv5 object detection camera
- Cross-compilation for ARM embedded target

---

## Build Commands

### Demo Applications (CMake)

**Native x86 Build (SDL Simulation):**
```bash
cd Demo/DeskBot_demo
mkdir -p build && cd build
cmake ..
make -j$(nproc)
# Run: ../bin/main
```

**Cross-Compilation for ARM (RV1106):**
```bash
cd Demo/DeskBot_demo
mkdir -p build && cd build
cmake .. -DTARGET_ARM=ON
make -j$(nproc)
# Output: ../bin/main (copy entire bin/ folder to device)
```

**AIChat Client Standalone:**
```bash
cd Demo/AIChat_demo/Client
mkdir -p build && cd build
cmake .. -DTARGET_ARM=ON  # Remove flag for native build
make -j$(nproc)
```

### SDK Build (Full System Image)

```bash
cd SDK/rv1106-sdk

# Install dependencies first
sudo apt-get install -y git ssh make gcc gcc-multilib g++-multilib \
  module-assistant expect g++ gawk texinfo libssl-dev bison flex \
  fakeroot cmake unzip gperf autoconf device-tree-compiler \
  libncurses5-dev pkg-config bc python-is-python3

# Select board configuration (choose Echo-Mate option)
./build.sh lunch

# Build all components
./build.sh

# Individual components:
./build.sh clean kernel && ./build.sh kernel    # Kernel only
./build.sh clean rootfs && ./build.sh rootfs    # Rootfs only
./build.sh firmware                             # Package firmware
./build.sh allsave                              # Build all + save
```

### Running Single Tests

This project uses hardware integration tests rather than unit tests. Test scripts are located at:
```
SDK/rv1106-sdk/output/out/rootfs_uclibc_rv1106/rockchip_test/
```

---

## Code Style Guidelines

### Language Standards
- **C code**: C99 (LVGL officially supports C99+)
- **C++ code**: C++17
- Set in CMakeLists.txt: `set(CMAKE_C_STANDARD 99)` and `set(CMAKE_CXX_STANDARD 17)`

### File Organization

```
DeskBot_demo/
├── bin/              # Executables (gitignored)
├── build/            # Build artifacts
├── common/           # Hardware abstraction layer
├── conf/             # Configuration headers (dev_conf.h, version.h)
├── gui_app/          # LVGL UI layer
│   ├── common/       # UI library extensions
│   ├── pages/        # Individual app pages
│   └── ui.c/h        # Main UI entry
├── lvgl/             # LVGL submodule
├── utils/            # Utility functions
├── lv_conf.h         # LVGL configuration
├── main.c            # Entry point
└── toolchain.cmake   # Cross-compile toolchain
```

### Naming Conventions

**C Code (LVGL style):**
- Functions: `snake_case` (e.g., `ui_HomePage_init`, `lv_linux_disp_init`)
- Variables: `snake_case` (e.g., `sample_rate`, `frame_duration`)
- Structs/Typedefs: `snake_case_t` suffix (e.g., `ui_app_data_t`, `lv_lib_pm_t`)
- Constants/Macros: `UPPER_SNAKE_CASE` (e.g., `LV_USE_SIMULATOR`, `_APP_NUMS`)

**C++ Code:**
- Classes: `PascalCase` (e.g., `AudioProcess`, `Application`, `StateMachine`)
- Member functions: `camelCase` (e.g., `startRecording`, `getRecordedAudio`)
- Member variables: `snake_case_` with trailing underscore (e.g., `sample_rate_`, `audio_processor_`)
- Static members: `snake_case_` with trailing underscore
- Getters/Setters: `get_memberName()` / `set_memberName()`

### Include Statements

```c
// Standard library first (angle brackets)
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <pthread.h>

// External libraries (angle brackets)
#include <opus/opus.h>
#include <portaudio.h>

// Project headers (quotes, relative path)
#include "ui.h"
#include "./pages/ui_HomePage/ui_HomePage.h"
#include "../Utils/user_log.h"
```

### Header Guards

Use traditional `#ifndef` guards:
```c
#ifndef APPLICATION_H
#define APPLICATION_H

// ... content ...

#endif // APPLICATION_H
```

### Formatting (No .clang-format detected)

Follow these conventions:
- Indent: 4 spaces (no tabs in source)
- Braces: Opening brace on same line for control structures
- Line length: ~100 characters max
- Pointer declaration: `Type* name` (asterisk with type)

### Error Handling

**C Code:**
```c
if (error != OPUS_OK) {
    USER_LOG_ERROR("Opus initialization failed: %s", opus_strerror(error));
    return false;
}
```

**C++ Code:**
```cpp
try {
    // operation
} catch (const std::exception& e) {
    std::cerr << "Error: " << e.what() << std::endl;
    return EXIT_FAILURE;
}
```

### Logging

Use the project's logging macro:
```c
USER_LOG_INFO("Into Idle state.");
USER_LOG_ERROR("Failed to initialize Opus encoder/decoder.");
```

---

## Cross-Compilation Notes

### Toolchain Path
The `toolchain.cmake` references SDK path:
```cmake
set(SDK_PATH "/home/ljx/Echo-Mate/SDK/rv1106-sdk")
```
**Important:** Update `SDK_PATH` in `toolchain.cmake` to match your environment.

### Sysroot Dependencies
ARM builds require the SDK sysroot for libraries like:
- portaudio-2.0
- opus
- jsoncpp
- websocketpp

### Build Options
- `TARGET_ARM=ON` - Enable cross-compilation
- `LV_USE_SIMULATOR` - Toggle in `conf/dev_conf.h` (1=SDL simulation, 0=device)

---

## Key Dependencies

| Library | Purpose | CMake Package |
|---------|---------|---------------|
| LVGL | GUI framework | submodule |
| SDL2 | Simulation display | `find_package(SDL2)` |
| PortAudio | Audio I/O | `pkg_check_modules(PORTAUDIO portaudio-2.0)` |
| Opus | Audio codec | `pkg_check_modules(OPUS opus)` |
| jsoncpp | JSON parsing | `pkg_check_modules(JSONCPP jsoncpp)` |
| websocketpp | WebSocket client | `find_package(WEBSOCKETPP)` |
| RKNN | NPU inference | ARM-only, linked from yolov5_demo |

---

## Important Files to Know

| File | Purpose |
|------|---------|
| `conf/dev_conf.h` | Device configuration (simulator mode, pins) |
| `lv_conf.h` | LVGL feature flags |
| `utils/system_para.conf` | Runtime config (API keys, WiFi) |
| `toolchain.cmake` | Cross-compile settings |
| `SDK/rv1106-sdk/project/cfg/BoardConfig_IPC/*.mk` | Board configurations |

---

## Common Tasks

### Adding a New UI Page
1. Create directory: `gui_app/pages/ui_YourPage/`
2. Create files: `ui_YourPage.c`, `ui_YourPage.h`
3. Add to `gui_app/CMakeLists.txt`
4. Register in `ui.c` apps array
5. Increment `_APP_NUMS` macro

### Modifying Cross-Compile Settings
1. Edit `toolchain.cmake` for compiler/sysroot paths
2. Run `cmake .. -DTARGET_ARM=ON` to rebuild

### Adding C++ Code to C Project
Use C interface wrapper pattern (see `AIChat_demo/Client/c_interface/`):
```c
// C++ implementation with extern "C" wrapper
extern "C" {
    void* AIChat_Create();
    void AIChat_Destroy(void* handle);
    int AIChat_Process(void* handle, const char* input);
}
```

---

## Repository Links

- Hardware: https://oshwhub.com/no_chicken/ai-desktop-robot-echo
- Manual: https://no-chicken.xyz/
- Demo Video: https://www.bilibili.com/video/BV161ZaYyEmF/
