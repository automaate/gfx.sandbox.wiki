# ![Microchip Technology](images/mhgs.png) Changing Ui Orientation

*Change UI Orientation* is the starting point for learning to establish a UI presentation at 90, 180 or 270 degrees. The default orientation for many designs is 0.

The UI orientation does not always represent the physical orientation of the display. For example, the UI orientation of a portrait hardware display will have a short width and longer height. The UI orientation of a landscape hardware display will have a longer width and a shorter height. It is possible to change UI rendering to support an orientation that does not match the physical hardware.

Orientation setting is controlled by MHC and the graphics composure utilities. No coding is required to configure the UI orientation.

Orientation is accomplished in two ways: through Software and/or Driver. You will use software orientation settings for most integrated-display controllers such as: LCC and GLCD using graphics composer. You will use driver orientation settings for external controllers using the external display controller component. In some cases you will need both software and driver configuration.

Changes to orientation are not dynamic. This changes are not runtime accessible.

# MHC - Microchip Harmony Configurator

MHC is the primary tool used to configure a Harmony project. The graphics subsystem provides components and tools to configure the display configuration. These are:

* GFX Core LE
* LE Display Driver components
* Graphics Composer 

## GFX Core LE

The GFX Core LE located in the project graph, contains **Display Settings**. These settings define the physical layout of the display and its orientation. This is usually defines the factory setting of the display. Note: Do not change these values when configuring UI orientation.

The following image illustrates a physical display of size 480x272 with default orientation of 0 degrees. This is considered a landscape WQVGA display.

![Microchip Technology](images/orient_gfx_core.png)

## LE Display Driver Components

LE Display Driver Components contain configuration settings for a variety of display drivers. There is a separate component for each integrated display driver and a general component for a class of external display drivers. Configuring orientation for these components are detailed below. 

To set orientation via an LE Display Driver Component. Click the LE Display Driver Component. For example, the image below illustrates the Configuration Options for ili9488 External Controller Component. 

![Microchip Technology](orient_le_display_driver.png)

For specific configuration see the How-To guides below.

## Graphics Composer

Legato Graphics Composer provides software orientation support for UI designs using display drivers that have no orientation support. For example, the LCC and GLCD integrated display driver components have no orientation support. The only option for orientation changes are accomplished using Composer.

To set orientation via graphics composer you will launch graphics composer.

![Microchip Technology](images/launch_composer.png)

# How-To Guides

The guides below demonstrate orientation configuration by leveraging an existing released application to illustrate how to transition from a default to a new orientation.

* [Set 90 Degree Orientation - LCC Display Driver](Setting-Orientation-LCC-Display-Driver)
* [Set 270 Degree Orientation - GLCD Display Driver](Setting-Orientation-GLCD-Display-Driver)
* [Set 90 Degree Orientation = External Display Driver](Setting-Orientation-External-Display-Driver)


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)