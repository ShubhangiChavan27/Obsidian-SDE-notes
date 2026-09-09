## What is an Operating System?

An Operating System (OS) is ==system software== that manages all the resources of a computer. It works as an interface between the hardware and other software (application programs).

- It controls and monitors the execution of every program on the computer, including applications and other system software.
- It is a fully integrated set of specialized programs that handle all computer operations.
- Examples: Windows, Linux, Mac OS.

## Why Do We Need an OS?

- Without an OS, it is very difficult for any application to be user-friendly.
- The OS gives users an interface, which makes applications easy to use.
- The OS comes with many device drivers, which connect OS services to the hardware.
- The OS acts as a communication channel between hardware and software.
- It lets an application use the hardware without knowing the exact hardware details.
- It is present in every device, small or large, because every application needs it.

**How drivers work:** An application makes a common request (for example, to save a file). The OS receives this request and uses the correct driver to turn it into commands that the specific hardware understands.

The OS manages many hardware parts, such as:

- Processors
- Memory
- Chipsets
- Storage
- Networking
- Ports (VGA, HDMI, USB)
- Subsystem interfaces (PCIe)

## User Interface (UI)

Every OS needs a UI so users and administrators can interact with it. There are two main types:

- **CLI (Command Line Interface):** A text-based interface. Users type commands, parameters, and arguments. Common among advanced users and system administrators who repeat the same tasks often (for example, writing scripts to set up new computers).
- **GUI (Graphical User Interface):** A visual interface with icons and symbols. Users interact using a mouse, touchpad, or touchscreen (for example, double-clicking a file to open it). Common among casual or everyday users.

## Application Management

The OS launches and manages applications. It supports:
- Timesharing
- Handling interruptions
- Memory management
- Error handling

It also provides APIs, so applications can use OS and hardware functions without knowing the low-level details. For example, a ==Windows API== lets a program read keyboard/mouse input, create buttons and dialog boxes, or read and write files.

**Other services the OS provides to applications:**
1. **Multitasking** - Decides the order and time given to each application when many run together.
2. **Input/Output (I/O) Handling** - Manages communication between applications and hardware devices (disks, printers, ports).
3. **Status Messages** - Sends messages about the status of operations or errors.
4. **Batch Job Management**  - Manages batch jobs like printing, so the application does not have to.
5. **Parallel Processing** - On systems with multiple processors, the OS divides a program to run on them at the same time.
## Device Management

The OS manages hardware devices so that applications can use them without trouble.

1. **Identification and Configuration** - Identifies and sets up physical and logical devices.
2. **Device Driver Installation** - Installs the correct driver when the OS detects new hardware.
3. **Standardized Recording** - Stores device configuration in a standard structure (for example, the Windows Registry).
4. **Driver Updates** - Applies updates from manufacturers to keep devices working well and securely.
5. **Replacement Handling** - Installs and configures new drivers when a device is replaced.

_Example: Printer management_ - The OS identifies the correct printer and installs its driver, so applications can print without needing printer-specific commands.

## Types of Operating Systems

### 1. General-Purpose OS

Runs many kinds of applications on a wide range of hardware. Focuses on managing processes and hardware, so many applications can share resources reliably.

- **Examples:** Windows, Mac OS, Unix, Linux

### 2. Mobile OS

Built for smartphones and tablets, which have limited computing resources. Focuses on efficient performance, quick response, and handling data tasks like media streaming.

- **Examples:** Apple iOS, Google Android

### 3. Embedded OS

Used in dedicated devices that do one main job (ATMs, airplane systems, POS terminals, IoT devices). It is small, fast, and built to avoid crashing, since these devices must keep working reliably. Often stored on a chip inside the device.

- **Example:** Embedded Linux

### 4. Network OS (NOS)

Helps devices communicate on a local area network (LAN) by managing network protocols and packets. Mostly replaced today by general-purpose OSs with built-in networking, but still used in devices like routers, switches, and firewalls.

- **Examples:** Cisco IOS, RouterOS, ZyNOS

### 5. Real-Time OS (RTOS)

Used when a device must respond to real-world events within a fixed, predictable time (for example, industrial control systems with sensors and actuators). It avoids delays like buffering, which are acceptable in other OS types.

- **Examples:** FreeRTOS, VxWorks

> **Note:** These categories are not strict. For example, general-purpose OSs often include networking, and mobile OSs can run multiple apps at once, like general-purpose systems.

## Conclusion

- An OS is the link between computer hardware and the user. It manages resources and creates a user-friendly environment.
- Examples: Windows, Mac OS, iOS, Linux.
- OS types: general-purpose (Windows), mobile (iOS, Android), embedded (Embedded Linux), network (Cisco IOS), and real-time (FreeRTOS, VxWorks).
- Each type is built for a different need - desktops, mobile devices, embedded systems, networking equipment, and time-critical systems.