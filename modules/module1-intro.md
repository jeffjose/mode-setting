# Module 1: Introduction to DRM/KMS

## What Problem Does DRM/KMS Solve?

### The Old Way (Pre-KMS)

In the early days of Linux graphics, there were two separate systems:
- **X Server**: Handled mode setting, changing resolutions, configuring displays
- **DRI (Direct Rendering Infrastructure)**: Let applications render 3D graphics directly to hardware

Problems with this approach:
1. **Mode setting in userspace**: X Server ran privileged code to configure hardware
2. **VT switching was messy**: Switching between terminals and X required complex handoffs
3. **Suspend/resume issues**: X had to reconfigure displays after resume
4. **No text console after graphics**: Once graphics mode started, text console was gone
5. **Race conditions**: Multiple programs fighting over display configuration

### The New Way (KMS)

**Kernel Mode Setting (KMS)** moved display configuration into the kernel, where it belongs:
- Kernel owns the display hardware
- Kernel manages mode setting, configuration, and state
- User programs request what they want; kernel arbitrates
- Text console and graphics can coexist properly
- Suspend/resume handled cleanly by kernel

## What is DRM?

**DRM = Direct Rendering Manager** (nothing to do with "Digital Rights Management"!)

DRM is the **Linux kernel subsystem** that manages GPU and display hardware. It provides:
- **Memory management** for GPU buffers
- **Command submission** to GPUs
- **Display mode setting and configuration** (KMS)
- **Synchronization** primitives (fences, etc.)

Located in the kernel at: `drivers/gpu/drm/`

## What is KMS?

**KMS = Kernel Mode Setting**

KMS is the **display configuration part of DRM**. It handles:
- Querying available displays and capabilities
- Setting display resolutions and refresh rates
- Configuring the display pipeline
- Page flipping for smooth graphics
- Managing multiple displays

When we say "DRM/KMS programming," we usually mean: using the DRM subsystem to do mode setting and display control.

## The Display Pipeline: Key Concepts

Understanding KMS means understanding the hardware display pipeline. Here are the key objects:

### 1. Card

The GPU device itself. Appears as `/dev/dri/card0`, `/dev/dri/card1`, etc.
- **card0**: Usually your primary GPU (integrated or discrete)
- **card1**: Second GPU if you have one

You open this device file to interact with the GPU.

### 2. Connector

Physical outputs on your GPU: HDMI, DisplayPort, VGA, DVI, eDP (laptop screen), etc.

Properties:
- **Type**: HDMI-A, DP (DisplayPort), VGA, LVDS, eDP, etc.
- **Connection status**: connected, disconnected, unknown
- **EDID data**: Monitor identification and capabilities
- **Available modes**: Resolutions and refresh rates the monitor supports

Example: A laptop might have:
- Connector 0: eDP (built-in screen)
- Connector 1: HDMI-A
- Connector 2: USB-C/DisplayPort

### 3. Encoder

Converts pixel data from CRTC into a signal format for the connector.

- Each connector needs an encoder
- Different encoders for different signal types (HDMI, DisplayPort, etc.)
- Usually automatically paired with connectors by the kernel

You rarely configure these directly - the kernel handles it.

### 4. CRTC (CRT Controller)

The **scanout engine** that reads from a framebuffer and sends pixels to the display.

Key responsibilities:
- Reads pixel data from framebuffer memory
- Scans out pixels line by line to the encoder
- Controls timing (refresh rate, blanking periods)
- Triggers page flips and vsync events

Think of it as the "display channel" - your GPU might have 2-4 CRTCs, meaning you can drive 2-4 independent displays.

### 5. Plane

A **hardware layer** that can be composited by the CRTC.

Modern GPUs have multiple planes:
- **Primary plane**: The main framebuffer (required)
- **Cursor plane**: Hardware cursor (optional, usually 64x64 or 128x128)
- **Overlay planes**: Additional layers for video, subtitles, etc. (optional)

The CRTC composites these planes together in hardware before scanout.

### 6. Framebuffer

A **memory buffer** containing pixel data, with metadata describing its layout.

Properties:
- **Width and height**: Resolution
- **Pitch**: Bytes per row (may be larger than width × bytes-per-pixel due to alignment)
- **Pixel format**: XRGB8888, ARGB8888, RGB565, etc.
- **Memory handle**: Reference to the actual buffer (dumb buffer, GEM object, DMA-BUF, etc.)

The framebuffer doesn't contain the actual pixels - it's a **descriptor** that points to a buffer.

## The Pipeline in Action

Here's how it all connects:

```
Framebuffer → Plane → CRTC → Encoder → Connector → Physical Monitor
    (GPU memory)  (layer)  (scanout)  (signal)  (cable)     (display)
```

Example: Displaying a desktop on HDMI

1. **Framebuffer**: Contains your desktop pixels in GPU memory
2. **Plane**: Primary plane points to the framebuffer
3. **CRTC**: Reads from the plane, scans out at 1920x1080@60Hz
4. **Encoder**: Converts to HDMI signal format
5. **Connector**: HDMI-A connector sends signal through cable
6. **Monitor**: Displays the image

## Multiple Displays

With multiple CRTCs, you can have multiple independent displays:

```
Framebuffer 1 → Plane 1 → CRTC 0 → Encoder 0 → Connector 0 (HDMI) → Monitor 1
Framebuffer 2 → Plane 2 → CRTC 1 → Encoder 1 → Connector 1 (DP)   → Monitor 2
```

Each CRTC can:
- Show the same content (mirroring)
- Show different content (extended desktop)
- Run at different resolutions/refresh rates

## Hardware Composition with Overlay Planes

Modern GPUs can composite multiple planes in hardware:

```
Cursor Plane ───┐
                ├→ CRTC (composite) → Encoder → Connector
Primary Plane ──┤
                │
Overlay Plane ──┘
```

Benefits:
- **Zero-copy video**: Video player puts frames in overlay plane, GPU composites
- **Hardware cursor**: Smooth cursor movement without redrawing primary plane
- **Power efficiency**: GPU does composition, CPU doesn't touch pixel data

## Use Cases for Direct DRM/KMS

Who uses DRM/KMS directly?

1. **Wayland compositors**: Weston, Sway, KWin (Wayland), Mutter (GNOME)
2. **Embedded systems**: Digital signage, kiosks, automotive displays
3. **Game consoles**: Boot directly to game engine
4. **VR runtimes**: Direct display access for low latency
5. **Bare-metal graphics**: Bootloader splash screens, init graphics
6. **Testing and development**: Understanding how graphics work

## What We'll Build

In this tutorial, we'll:
1. **Query hardware**: Discover your GPUs, connectors, modes
2. **Display a static image**: Create a framebuffer, set a mode, show pixels
3. **Animate**: Use page flipping for smooth animation
4. **Draw graphics**: Software rendering and potentially 3D

By the end, you'll understand how graphics work at the lowest level in Linux!

## Quick Terminology Reference

| Term | What It Is |
|------|-----------|
| **DRM** | Direct Rendering Manager - kernel subsystem for GPUs |
| **KMS** | Kernel Mode Setting - display configuration part of DRM |
| **Card** | GPU device (`/dev/dri/card0`) |
| **Connector** | Physical output (HDMI, DisplayPort, etc.) |
| **Encoder** | Converts CRTC output to connector signal format |
| **CRTC** | Scanout engine that reads framebuffers |
| **Plane** | Hardware layer for composition |
| **Framebuffer** | Descriptor pointing to pixel buffer |
| **Mode** | Display resolution + timing (e.g., 1920x1080@60Hz) |
| **Dumb Buffer** | Simple CPU-accessible buffer (we'll use these) |
| **GEM** | Graphics Execution Manager - memory management |
| **Page Flip** | Atomically switch displayed framebuffer (for animation) |
| **VBlank** | Vertical blanking period - safe time to flip |
| **EDID** | Extended Display Identification Data - monitor info |

## Key Takeaways

1. **DRM is in the kernel** - it's not a userspace library
2. **KMS is the display part** - mode setting, configuration, scanout
3. **The pipeline flows**: Framebuffer → Plane → CRTC → Encoder → Connector → Monitor
4. **CRTCs are limited** - typically 2-4, limiting simultaneous displays
5. **Planes enable composition** - primary, cursor, and overlay planes
6. **libdrm is just a wrapper** - thin C library over kernel ioctls
7. **This is low-level** - Wayland/X11 are built on top of this

## Next Steps

In Module 2, we'll write actual code to:
- Open a DRM device
- Enumerate all the resources (connectors, CRTCs, encoders, planes)
- See your actual hardware configuration
- Understand the relationships between objects

Ready to see your GPU's internals? Let's go!
