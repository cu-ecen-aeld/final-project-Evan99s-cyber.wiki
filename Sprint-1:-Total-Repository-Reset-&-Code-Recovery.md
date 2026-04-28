
---

**Shared Schedule Board:** `[[Project & Tasks](https://github.com/users/Evan99s-cyber/projects/2)]`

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