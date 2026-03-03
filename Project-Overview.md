
TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Overview

TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

# Target Build System

The target build system for this project is Yocto. Yocto will be used to generate a custom Linux image for the Raspberry Pi 4, including the packages and services required for the temperature monitoring and fan control application.

# Hardware Platform

The hardware platform for this project is a Raspberry Pi 4 Model B. This board provides a quad-core ARMv8 CPU, sufficient RAM, and built-in networking, which makes it a good target for running a Yocto-based custom Linux image.
The Raspberry Pi 4 will be connected to an external temperature sensor and a cooling fan controlled through GPIO pins. The temperature sensor will provide the input data used by the software to decide when to enable or disable the fan.

# Open Source Projects Used

The project intends to use the open source Python web framework Flask to provide a simple web interface for monitoring the current temperature and fan state over the network. Flask will run as a service on the Raspberry Pi 4 and expose HTTP endpoints for reading sensor data and viewing basic status information. 

Flask project reference: https://flask.palletsprojects.com/

In addition to Flask, the project will rely on the standard Yocto layers and packages required to build a minimal Linux image for the Raspberry Pi 4. If any additional open source GPIO access libraries or web-related packages are added during implementation, they will be documented in this wiki.

# Previously Discussed Content

This project will make use of several topics that were previously discussed in the course:


Embedded Linux build systems (Yocto): Yocto will be used to build a custom Linux image for the Raspberry Pi 4, including the packages and configuration needed for the temperature monitoring and fan control application.


Linux services and startup: The temperature monitoring and fan control logic, as well as the Flask web server, will be integrated as systemd services so that they can be started automatically at boot and managed like other system services.


Linux networking: The project will use basic Linux networking concepts to allow remote access to the Raspberry Pi 4 over the network, exposing temperature and fan status through the Flask web interface.


General Linux user-space development: The application will run in user space on top of the custom image, using standard Linux tools and libraries introduced in the course.

# New Content

TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material

TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization

TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview

TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members. List high level role in the project for each member

# Schedule Page

TBD: Include link to shared schedule wiki page below.
