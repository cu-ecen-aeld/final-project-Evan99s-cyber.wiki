***

# Project Overview: Standalone Socket Server Appliance

### Goals and Motivation
The objective of this project is to build an "always-on" embedded socket server appliance (acting as a centralized logging or command node). To keep the engineering focused and robust, this project deliberately strips away the complex, multi-threaded application layers of recent coursework. Instead, the focus is entirely on bare-metal execution: establishing a pristine build environment, cross-compiling pure C code natively for ARM, and implementing OS-level daemonization so the application runs autonomously the moment the hardware receives power.

### Architecture Diagram
```text
  [Local Network Client] 
           | (TCP/IP)
           v
  [Raspberry Pi Hardware]
           |
  [Buildroot Custom Image]
           |-- /etc/init.d/S99socketserver (Automated Boot)
           |-- Linux Kernel
           |-- [Compiled C Socket Server Executable]
```

### Target Build System
Buildroot

### Hardware Platform
Raspberry Pi 

### Open Source Projects
No external open-source application projects or packages will be used. The project relies entirely on standard Buildroot base packages (e.g., Dropbear for SSH, standard C toolchains) to boot the board and establish a network connection.

### Previous Assignment Content
This project will utilize the pure C socket programming codebase from an early assignment. All progress and code from Assignments 5 and 6 are being explicitly abandoned in favor of reverting to a clean, stable version of this earlier project. 

### Course Content to be Covered
* **Buildroot Hardware Configuration:** Utilizing provided scripts to target physical hardware.
* **Cross-Compilation:** Creating custom `Config.in` and Makefiles (`.mk`) within Buildroot to compile the C application using the ARM toolchain.
* **Root Filesystem Overlays:** Injecting custom configuration and executable files directly into the generated filesystem.

### Content Not Yet Discussed / Covered
* **Daemonization & SysVinit:** Writing custom `/etc/init.d/` startup scripts to launch the C server as a background process (`start-stop-daemon`) automatically on system boot.
* **OS Signal Handling:** Modifying the pure C code to catch system signals (`SIGINT`, `SIGTERM`) to ensure graceful socket closure upon device shutdown.
* **Rapid Iteration via SCP:** Bypassing the slow SD card re-flashing process by compiling via the host toolchain and pushing binaries directly to the live board over SSH.

### Source Code Organization
* **Main Repository:** `[Insert Link to Final Project GitHub Repo]` 
    * This single repository will contain both the Buildroot configuration files and the C source code. 
    * To guarantee a pristine environment, the current GitHub repository data will be completely erased. A fresh force push of the local VM data (containing only the early, stable socket code) will be used to initialize the project structure.

### Team Members
* **Evan** - Solo Developer. 

---

# Schedule Page and Sprint 1

**Shared Schedule Board:** `[Insert Link to GitHub Projects Board]`

### Sprint 1 Objectives: The Clean Slate & Buildroot Integration
Sprint 1 focuses entirely on Phase 1 and Phase 2 of the technical roadmap: isolating the stable C code, verifying the hardware, and configuring the build system to cross-compile the application.

#### Sprint 1 Issues & Deliverables:

**Issue 1: Total Repository Reset & Code Recovery**
* **Assignee:** Evan
* **Definition of Done (DoD):** The final project GitHub repository is wiped clean. A force push from the local VM containing *only* the stable, early-assignment C socket code is committed. The C code includes a robust `while(1)` accept loop.
* **Status:** Not Started

**Issue 2: Buildroot Raspberry Pi Configuration**
* **Assignee:** Evan
* **Definition of Done (DoD):** The hardware configuration script is executed for the Raspberry Pi. A clean build is completed, and the resulting Buildroot configuration file is saved and committed to the repository.
* **Status:** Not Started
* **Blockers:** Blocked by Issue 1. 

**Issue 3: Custom Buildroot Package Setup**
* **Assignee:** Evan
* **Definition of Done (DoD):** A custom package directory is created within Buildroot for the C application. A `Config.in` and `.mk` file are written so that Buildroot successfully cross-compiles the C code natively for the ARM architecture during the build process.
* **Status:** Not Started
* **Blockers:** Blocked by Issue 2.

**Issue 4: Hardware Boot & Network Verification**
* **Assignee:** Evan
* **Definition of Done (DoD):** The completed image is flashed to an SD card. The Raspberry Pi boots successfully, and root access is verified via SSH (Dropbear) from the host machine.
* **Status:** Not Started
* **Blockers:** Blocked by Issue 2.