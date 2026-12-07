# CPP-Java-Data-Structures-Algorithms

Data structures and algorithms written by hand in **C++** and **Java**. Everything is compiled and tested inside a
**Docker** container, so the toolchain is the same on any machine. Two **PowerShell** scripts take a fresh
Windows PC to a built image in one run.

> **Status:** proof of concept. The host-setup → Docker-build pipeline works end to end.
> The data structure code is in progress (see [Roadmap](#roadmap)).

---

## Tech stack

| Layer            | Tools                                                                 |
|------------------|-----------------------------------------------------------------------|
| Host (Windows)   | PowerShell, winget, WSL 2, Docker Desktop, Git, VS Code               |
| Container base   | Ubuntu 24.04                                                          |
| C++              | g++ / `build-essential`, Make, CMake, GDB, GoogleTest (`libgtest-dev`) |
| Java             | OpenJDK 21 (headless), Maven, JUnit 5 (5.11.4)                        |

## Repository layout

```
.
├── requirements_setup.ps1     # Step 1: checks for and installs host dependencies (run as Admin)
├── configure_run_docker.ps1   # Step 2: makes sure Docker is up, then builds the image
├── Dockerfile                 # Ubuntu 24.04 image with the C++ and Java toolchains
├── cpp/
│   ├── Makefile
│   ├── include/
│   │   ├── linked_list.h
│   │   └── linked_list.cpp
│   └── tests/
│       └── linked_list_test.cpp
└── java/
    └── pom.xml                # Java 21 + JUnit 5 build config
```

## How the pipeline works

1. **`requirements_setup.ps1`** (Administrator)
   - Checks the Windows uninstall registry for **Git**, **WSL**, **Docker Desktop** and **VS Code**.
   - Installs whatever is missing with `winget` (or `wsl --install` for WSL) and stops on the first failure.
   - Asks `y/n` before continuing to the next script.
2. **`configure_run_docker.ps1`**
   - Checks that Docker Desktop is installed.
   - Starts Docker Desktop if it isn't running.
   - Polls `docker info` (2-minute timeout) until the engine responds.
   - Builds the image: `docker build -t liam-cpp-java-ds-cicd-pipeline .`
3. **`Dockerfile`**
   - Builds in stages from `ubuntu:24.04` and installs the C++ and Java toolchains in one cached `apt` layer.
   - Clears the apt lists afterwards to keep the image small.

## Getting started

### Prerequisites
- Windows 10/11 with `winget` (App Installer)
- An Administrator PowerShell session
- Hardware virtualization enabled in BIOS (needed by WSL 2 / Docker)

### Run it

```powershell
git clone https://github.com/LiamEinspahr/CPP-Java-Data-Structures-Algorithms.git
cd CPP-Java-Data-Structures-Algorithms

# Allow local scripts for this session only
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

.\requirements_setup.ps1
```

Answer `y` at the prompt to go straight on to building the Docker image.

> **First-time WSL install:** Windows needs a reboot after WSL is installed. Reboot, then run
> `requirements_setup.ps1` again.

### Explore the image

```powershell
docker run --rm -it liam-cpp-java-ds-cicd-pipeline
```

This opens a bash shell in `/usr/src/app/cpp` with `g++`, `make`, `gdb`, `java` and `mvn` ready to use.

## Roadmap

- [x] Host dependency setup script
- [x] Docker Desktop launch + readiness check
- [x] Base image with C++ and Java toolchains
- [ ] C++ linked list, stack, queue + GoogleTest suite
- [ ] C++ `Makefile` build/test targets
- [ ] Java linked list, stack, queue + JUnit 5 tests
- [ ] Copy source into the image and run all tests when the container starts
- [ ] More data structures & algorithms
