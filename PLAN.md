# KMS/DRM Graphics Learning Plan (Python Implementation)

## Overview
This plan walks through Linux's Kernel Mode Setting (KMS) and Direct Rendering Manager (DRM) APIs for direct hardware graphics control. These are the low-level APIs used by Wayland compositors and other graphics applications.

We'll use **Python** as the primary language for learning, with **Rust examples as optional** supplements. Python allows faster iteration and interactive exploration, letting us focus on the graphics concepts rather than language details.

## Prerequisites
- Python fluency (for primary examples)
- Basic Rust knowledge (optional, for supplementary examples)
- Basic understanding of Linux device drivers
- Basic knowledge of graphics concepts (framebuffers, display modes, etc.)

## Understanding the Layers

It's important to understand what we're building on:

1. **Kernel (DRM/KMS)**: Lives in the Linux kernel, exposed via `/dev/dri/card*` device files
2. **System Calls (ioctl)**: The kernel interface uses `ioctl()` calls with specific command codes
3. **libdrm (C library)**: A thin wrapper around those ioctls, providing functions like `drmModeGetResources()`
4. **pydrm (Python bindings)**: Calls libdrm functions from Python

### Why Use libdrm/pydrm Instead of Raw ioctls?

**libdrm doesn't hide the magic!** The concepts we want to learn are:
- How the display pipeline works (Connector → Encoder → CRTC → Plane)
- What resources exist and how to query them
- How to create buffers and framebuffers
- How mode setting and page flipping work

libdrm provides a clean interface to these concepts without forcing us to manually pack C structs. We could use raw `ioctl()` calls, but we'd spend time debugging struct alignment instead of learning graphics.

Think of it like networking: using sockets doesn't hide how TCP works - it lets you focus on the protocol, not byte-packing. Similarly, libdrm lets us focus on KMS concepts, not ioctl marshalling.

## Learning Modules

### Module 1: Introduction to DRM/KMS
**Goal**: Understand what DRM/KMS is and why it exists

- What is DRM (Direct Rendering Manager)?
- What is KMS (Kernel Mode Setting)?
- Use cases: Wayland compositors, bare-metal graphics, embedded systems
- Key concepts: Cards, Connectors, Encoders, CRTCs, Planes, Framebuffers

### Module 2: Opening and Querying DRM Devices
**Goal**: Discover available graphics hardware

- Opening `/dev/dri/card*` devices
- Getting card capabilities
- Enumerating resources:
  - Connectors (HDMI, DisplayPort, VGA, etc.)
  - Encoders (convert CRTC output to connector format)
  - CRTCs (scanout engines that read framebuffers)
  - Planes (hardware layers for compositing)
- Understanding the resource relationships
- Querying current configuration

### Module 3: Understanding Display Modes
**Goal**: Learn about display modes and EDID

- What is EDID (Extended Display Identification Data)?
- Reading monitor capabilities
- Understanding mode timings (resolution, refresh rate, clocks)
- Preferred modes vs. available modes
- Mode validation

### Module 4: Creating Dumb Buffers
**Goal**: Create simple CPU-accessible framebuffers

- What are "dumb buffers"? (Simple, CPU-accessible buffers)
- Creating a dumb buffer
- Mapping buffers to user space
- Writing pixel data directly
- Buffer formats (RGB, XRGB8888, etc.)

### Module 5: Framebuffer Objects
**Goal**: Connect buffers to the display pipeline

- Creating framebuffer objects from buffers
- Understanding framebuffer IDs
- Pitch, width, height, and format
- Attaching framebuffers to CRTCs

### Module 6: Mode Setting - Basic Display
**Goal**: Display a static image on screen

- Setting up a connector + encoder + CRTC pipeline
- Setting the display mode
- Performing mode setting with `drmModeSetCrtc`
- Displaying a simple pattern (e.g., colored bars, gradient)
- Cleaning up and restoring previous mode

### Module 7: Page Flipping and Animation
**Goal**: Create smooth animations using double buffering

- Understanding page flipping vs. direct rendering
- Using `drmModePageFlip` for tear-free updates
- Double buffering technique
- Waiting for vblank events
- Creating simple animations (moving shapes, color transitions)

### Module 8: Drawing Graphics
**Goal**: Render more complex 2D graphics

- Software rendering basics
- Drawing primitives (lines, rectangles, circles)
- Using software rasterization libraries if needed
- Implementing a simple 2D scene

### Module 9: Introduction to 3D Rendering (Optional)
**Goal**: Understand 3D rendering pipeline integration

- Overview of GBM (Generic Buffer Manager)
- Overview of EGL for creating rendering contexts
- OpenGL/Vulkan integration with DRM
- Rendering 3D content to DRM buffers
- Simple 3D animation example

### Module 10: Advanced Topics (Optional)
**Goal**: Explore advanced DRM features

- Atomic mode setting (newer, more robust API)
- Hardware planes for zero-copy composition
- VSync and timing control
- Multi-display configurations
- DRM leasing (for VR headsets)

## Implementation Notes

### Python Packages
- `pydrm` - Python bindings for libdrm (if available)
- `ctypes` - Built-in FFI library (fallback for calling libdrm directly)
- `mmap` - Built-in module for memory mapping buffers
- `fcntl` - Built-in module for device ioctls (if needed)
- `Pillow` or `numpy` - For image manipulation and pixel data

### Rust Crates (Optional)
If you want to see Rust implementations alongside Python:
- `drm` - Safe Rust bindings for DRM
- `drm-ffi` - Low-level FFI bindings
- `gbm` - Generic Buffer Manager
- `nix` - Unix system calls

### Safety Considerations
- Proper cleanup to avoid leaving displays in bad states
- Saving and restoring previous mode settings
- Error handling for device access failures
- Handling display disconnection

### Testing Environment
- Can test on:
  - Real hardware (recommended for full experience)
  - Virtual machines with GPU passthrough
  - Virtual consoles (Ctrl+Alt+F2, etc.)
- Requires appropriate permissions (usually `video` group membership)

## Expected Outcomes
By the end of this plan, you will:
1. Understand how Linux graphics work at the kernel level
2. Be able to take control of displays directly
3. Create simple graphics applications without a windowing system
4. Have foundation knowledge for understanding Wayland, X11, and graphics drivers
5. Know how to do bare-metal graphics programming on Linux
