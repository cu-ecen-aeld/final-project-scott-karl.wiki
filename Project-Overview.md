# Overview

## Project Goals and Motivation

This project builds upon previous `Advanced Embedded Linux Development Specialization` coursework to create a complete communication pipeline from a remote client to an LCD display. Key goals include:

- Implement an end-to-end system where a remote client accepts keyboard input and sends strings that are displayed on an I2C LCD connected to the Raspberry Pi
- Develop a custom I2C display kernel driver with actual hardware communication using supported commands from the LCD's datasheet for writing characters, clearing the screen, turning on/off the backlight, etc...)
- Create a Windows client application that interfaces with the Raspberry Pi server

## System Block Diagram

> **Note:** Requires a Markdown viewer that supports Mermaid diagrams (e.g., GitHub, VS Code with Markdown Preview, or similar).

```mermaid
graph LR
    Keyboard["Keyboard<br/>(User Input)"]

    subgraph Windows["Windows Computer"]
        ClientApp["Client App"]
    end
    
    subgraph RaspberryPi["Raspberry Pi 5"]
        subgraph UserSpace["User Space"]
            UserServer["Server App"]
        end
        
        subgraph KernelSpace["Kernel Space"]
            CharDev["Char Device Driver<br/>(For Initial Testing)"]
            I2CDev["I2C Device Driver"]
        end
        
        subgraph Hardware["Hardware"]
            I2CBus["I2C Bus"]
            LCD["LCD Display"]
        end
    end
    
    Keyboard --> ClientApp
    ClientApp -->|TCP/IP| UserServer
    UserServer --> CharDev
    UserServer --> I2CDev
    I2CDev -->|I2C Protocol| I2CBus
    I2CBus --> LCD
```

# Target Build System

This project will use **Yocto** as the build system.

# Hardware Platform

The target hardware platform is a **Raspberry Pi 5** with an I2C LCD display connected to the I2C bus. The Raspberry Pi is included in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

I plan to buy the hardware myself and will not require borrowing boards from the department.

# Open Source Projects Used

No open source projects will be used (aside from Yocto itself).

# Previously Discussed Content

This project leverages work from my previous class assignments, specifically from [assignment-9-scott-karl repository](https://github.com/cu-ecen-aeld/assignment-9-scott-karl) and [assignments-3-and-later-skarl1192 repository](https://github.com/cu-ecen-aeld/assignments-3-and-later-skarl1192), which includes:

- **User-space server application**: Socket-based server for accepting client connections and handling data transmission
- **aesdchar character device kernel module**: Character device driver for interfacing between user space and kernel space

These components were covered in previous assignments/lectures. The socket server will be modified to support this project's goals by communicating between the Client App running on Windows and the new I2C device driver. The character device kernel module will be used for initial testing of the RPi 5 setup and will not be modified.

# New Content

## Content Discussed in Class

- User-space server application communicating with a pure character-device kernel module (which doesn't control hardware)
- Kernel modules
- Device trees
- Using Yocto to create a custom Linux image
- TCP/IP Socket Servers

## New Content Not Yet Discussed in Class

- **I2C Bus Communication & Display Driver Development**: Custom kernel driver for interfacing with I2C LCD hardware, which includes I2C bus communication and controling a hardware peripheral
- **Windows Client Application**:Cross-platform client development for connecting to the embedded server
- **Complete Hardware I/O Pipeline**: Full integration from network socket through kernel space to physical hardware output

# Shared Material

See the [Previously Discussed Content](#previously-discussed-content) section for details on shared material from previous coursework.

# Source Code Organization

The Yocto build system and project wiki will be hosted in [final-project-scott-karl](https://github.com/cu-ecen-aeld/final-project-scott-karl)

All application implementations will be hosted in [assignments-3-and-later-skarl1192](https://github.com/cu-ecen-aeld/assignments-3-and-later-skarl1192), which will contain:

- Windows Client application
- Raspberry Pi server application
- aesdchar character device kernel module
- I2C display kernel module

The Yocto build recipes in the final-project repository will reference the implementations in the assignments repository.

No additional repositories will be used.

# Group Overview

This is not a group project.

## Team project members

- **Scott Karl**: Single team member responsible for all aspects of the project including design, implementation, testing, and documentation.

# Schedule Page

[Final Project Schedule](https://github.com/users/scott-karl/projects/1)

# Student Video Demos

[Final Project Video](https://github.com/cu-ecen-aeld/final-project-scott-karl/wiki/Scott's-Final-Project-Video)

