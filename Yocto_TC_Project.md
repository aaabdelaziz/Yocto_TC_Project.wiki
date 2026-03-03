# Project Overview 

## Project goals and motivation

The goal of this project is to implement an embedded thermal management system running on a Raspberry Pi 4.
The system will periodically read temperature data from a hardware temperature sensor and automatically control a cooling fan based on configurable temperature thresholds. This provides a simple but realistic example of how Linux-based embedded systems can monitor hardware conditions and react in real time to protect the system or improve user comfort.

In addition to basic fan control, the project will also expose temperature readings and fan state through a simple network interface using a Flask-based web application. This demonstrates how embedded Linux devices can integrate sensing, control, and networking features in a single system image built with Yocto.

## System diagram

A high-level view of the system is as follows:

- Raspberry Pi 4 running a Yocto-based Linux image  
- Temperature sensor connected to the Raspberry Pi 4 (for example via GPIO or I2C)  
- Cooling fan connected to a GPIO-controlled driver  
- User accesses a Flask web interface over the network to view temperature and fan status

## System Architecture Block Diagram

```mermaid
graph TD
    %% Node Definitions
    subgraph Hardware_Layer [Hardware Layer]
        A[Temperature Sensor] -- I2C/GPIO Data --> B
        B[Raspberry Pi 4 Model B] -- GPIO Signal --> C[Cooling Fan]
    end

    subgraph OS_Layer [Yocto-Based Linux OS]
        D[Linux Kernel / BSP] --> E[systemd Service Manager]
        E --> F[libgpiod / GPIO Interface]
    end

    subgraph Application_Layer [User Space Applications]
        G[Thermal Controller Logic] -- Polling --> A
        G -- Logic Decision --> F
        G -- Status Updates --> H[Flask Web Server]
        H -- Port 5000 --> I[Remote User Browser]
    end

    %% Connectivity
    B --- D
    F --- C

    %% Styling
    style B fill:#f96,stroke:#333,stroke-width:2px
    style G fill:#bbf,stroke:#333,stroke-width:2px
    style H fill:#bbf,stroke:#333,stroke-width:2px
    style I fill:#dfd,stroke:#333,stroke-dasharray: 5 5

graph TD
    %% Define Styles
    classDef hardware fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef os fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef apps fill:#f1f8e9,stroke:#33691e,stroke-width:2px;
    classDef network fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;

    subgraph Hardware_Layer [Hardware Layer]
        A[Temp Sensor] -- I2C/GPIO --> B[Raspberry Pi 4]
        B -- GPIO Out --> C[Cooling Fan]
    end

    subgraph Yocto_OS [Yocto-Based Linux OS]
        B --> D[Kernel / BSP Layer]
        D --> E[systemd Services]
    end

    subgraph App_Layer [User Space Applications]
        E --> F[Thermal Controller Logic]
        E --> G[Flask Web Server]
        F -- Reads Data --> A
        F -- Toggles Pin --> C
        G -- Reads Status --> F
    end

    subgraph Access [Network Interface]
        H[Remote User Browser] -- HTTP Request --> G
    end

    %% Apply Styles
    class A,B,C hardware;
    class D,E os;
    class F,G apps;
    class H network;

## Target build system selected

The target build system for this project is **Yocto**. Yocto will be used to generate a custom Linux image for the Raspberry Pi 4, including the packages and services required for the temperature monitoring and fan control application, as well as the Flask web interface.

## Hardware platform selected

The hardware platform for this project is a **Raspberry Pi 4 Model B**. This board provides a quad-core ARMv8 CPU, sufficient RAM, and built-in networking, which makes it a good target for running a Yocto-based custom Linux image.

The Raspberry Pi 4 will be connected to an external temperature sensor and a cooling fan controlled through GPIO pins. The temperature sensor will provide the input data used by the software to decide when to enable or disable the fan.

## Any open source projects intended to be used with the project

The project intends to use the open source Python web framework **Flask** to provide a simple web interface for monitoring the current temperature and fan state over the network. Flask will run as a service on the Raspberry Pi 4 and expose HTTP endpoints for reading sensor data and viewing basic status information.

Flask project reference: https://flask.palletsprojects.com/

In addition to Flask, the project will rely on the standard Yocto layers and packages required to build a minimal Linux image for the Raspberry Pi 4. If any additional open source GPIO access libraries or web-related packages are added during implementation, they will be documented in this wiki.

## Any previous assignment content intended to be used with the project

I do not plan to directly reuse any source code or configuration files from previous assignments in this course for this project. The Yocto configuration and application code for the temperature-controlled fan system will be developed specifically for this final project.

If any small portions of previous assignment work are reused or adapted during implementation, this reuse will be documented in the project repository and wiki.

## Previously discussed course content intended to be covered by the project implementation

This project will make use of several topics that were previously discussed in the course:

- **Embedded Linux build systems (Yocto):** Yocto will be used to build a custom Linux image for the Raspberry Pi 4, including the packages and configuration needed for the temperature monitoring and fan control application.  
- **Linux services and startup:** The temperature monitoring and fan control logic, as well as the Flask web server, will be integrated as systemd services so that they can be started automatically at boot and managed like other system services.  
- **Linux networking:** The project will use basic Linux networking concepts to allow remote access to the Raspberry Pi 4 over the network, exposing temperature and fan status through the Flask web interface.  
- **General Linux user-space development:** The application will run in user space on top of the custom image, using standard Linux tools and libraries introduced in the course.

## Content not yet discussed or not covered in the course

This project will also include some content that has not been fully covered in the course materials:

- **Python Flask web development:** Flask will be used to implement a simple web application that exposes HTTP endpoints and HTML pages for viewing temperature data and fan status. This requires learning the basics of Flask routing, templates, and running a web server on an embedded Linux device.  
- **Raspberry Pi GPIO control from user space:** The project will require controlling GPIO pins on the Raspberry Pi 4 to switch the cooling fan on and off. I will explore user-space GPIO control options (for example, using Python libraries or sysfs/libgpiod interfaces) and integrate them with the temperature monitoring logic.

Any additional topics or libraries that are introduced during implementation will be documented in the project wiki as the project evolves.

## How you intend to organize the source code related to your project

The main project repository for this final project is:  
`https://github.com/aaabdelaziz/Yocto_TC_Project`

- The Yocto build configuration and metadata for building the Raspberry Pi 4 image will be stored in this repository (Yocto_TC_Project).  
- The temperature monitoring and fan control application code, including the Python Flask web application, will also be stored in this same repository under separate source directories (for example, `app/` or `src/`).  
- At this time, I do not plan to use any additional repositories for the project. If additional repositories are created (for example, for experiments or separate tools), links to those repositories will be added to this wiki.

## Team members and roles

This project is an **individual project**. All Yocto configuration, application development, and testing will be performed by a single student (Ahmed Abdelaziz).

## Link to shared schedule page

Schedule page: [[Schedule]]
