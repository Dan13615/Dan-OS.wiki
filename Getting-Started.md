# Getting Started with DanOS

Welcome to the DanOS project! This guide will help you set up your development environment and compile your first version of DanOS. Whether you're new to operating system development or an experienced developer, this guide will walk you through the essentials.

## System Requirements
- GNU Make
- [Docker](https://www.docker.com/) for creating our build-environment.
- [Qemu](https://www.qemu.org/) for emulating our operating system.
- A text editor or IDE for writing code.

## 1. Setting Up the Development Environment

### Step 1: Install Required Tools

Install the essential packages using your package manager:

```
sudo apt update
sudo apt install -y build-essential qemu curl apt-transport-https ca-certificates software-properties-common 
sudo apt install docker.io -y
```

### Step 2: Clone the DanOS repository to your local machine:

```
git clone https://github.com/your-username/DanOS.git
cd DanOS
```

### Step 3: Setup docker image for building environment:

```
docker build . -t dan-os
```

## 2. Building DanOS

### Step 1: enter build environment:

```
docker run --rm -it -v "$(pwd)":/root/env dan-os
```

### Step 2: Build the OS

```
make build # Building OS using makefile
```

```
make clean # Cleaning the build
make help  # for more commands
```

### Step 3: Test the build

Exit the docker environment to prevent errors:
```
exit
```

## Step 4: Emulate

You can emulate your operating system using [Qemu](https://www.qemu.org/):
```
qemu-system-x86_64 -cdrom build/x86_64/DanOS.iso
```
or using Makefile:
```
make build
```

- You also should be able to load the operating system on a USB drive and boot into it when you turn on your computer, check your BIOS setup to unable secure boot options and enable legacy boot.

## Step 5: Cleanup

Remove the build-evironment image:

```
docker rmi dan-os -f
```

## Next Steps

- Explore the [Project Structure](https://github.com/Dan13615/Dan-kernel/wiki/Getting-Started/Project-Structure) to understand the codebase.