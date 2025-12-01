# Overview

This page provides an overview of Scott Karl's contribution to the AESD Final Project

# Video Outline

See [Scott's Final Project Video](https://drive.google.com/file/d/1VTcbVnM_G9_y_NG7-0_-xxb5mmGYlA1W/view?usp=sharing)

The video demonstrates:

* Overview of the complete system architecture: Windows Client → TCP/IP → Raspberry Pi Server → I2C LCD Driver → LCD Display
* Demonstration of the Windows client application sending text to the LCD display
* LCD control features including clear screen, backlight toggle, cursor control, and display scrolling
* Overview of the LCD display pinout, I2C backpack pinout, and brief explanation of the I2C message format used to drive the pins

## Challenges

My most difficult challenge when implementing this project was:

* **Implementing the I2C Communication Protocol for the LCD Display**: This required understanding that the LCD display itself did not natively support I2C. Instead, it was equipped with an I2C "backpack" that communicated with the Raspberry Pi (RPi 5) and drove the display's input pins. This setup forced me to thoroughly examine the LCD display datasheet, the I2C backpack datasheet, and the provided example code to reverse-engineer the exact I2C message format.

    To successfully write text and commands, I had to develop a driver that manually toggled the I2C backpack's output pins in a specific sequence. This complex protocol involved splitting every command into two 4-bit "nibbles" and sending three separate I2C messages to latch each one. Consequently, I had to transmit six I2C frames just to write a single byte of data to the display.

## Lessons Learned

The most important topics I learned from this project were:

* **Kernel and driver engineering**: I learned how to implement an in-kernel I2C driver that also functioned as a character device for user-space control. Specifically, I learned the required startup sequence for an I2C character driver: registering with the I2C core, allowing the Device Tree to trigger the probe function, and using alloc_chrdev_region(), cdev_add(), and device_create() to expose the device as /dev/aesdlcd. I learned how to implement non-standard character operations (clear, cursor positioning, backlight control, scrolling) using ioctl and how to ensure the driver met HD44780 requirements through timed I2C sequences.

* **Low-level hardware & device-tree integration**: I learned how to integrate custom hardware by reading datasheets, reverse-engineering the I2C backpack wiring, and implementing complex low-level protocols, such as the 4-bit nibble protocol using multi-frame I2C writes. I also learned how to add a Device Tree overlay and Yocto recipe so the kernel correctly bound the custom driver at boot time.

* **System integration and networking**: I learned how to implement reliable client-server TCP/IP communication by building both a Windows TCP/IP client and a Raspberry Pi TCP/IP server. I learned how to manage connection states and how to implement a protocol to send both plain text and IOCTL-style control commands over the network connection.
