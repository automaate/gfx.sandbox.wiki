# ![Microchip Technology](images/mhgs.png) Changing UI Orientation

Changing UI Orientation is the starting point for learning to produce a Microchip Harmony Graphics Suite UI design at 0, 90, 180 or 270 degrees. The default orientation for many designs is the physical hardware orientation of the display as manufactored.

The UI orientation does not always have to represent the physical orientation of the display. For example, the UI orientation of a portrait hardware display will have a short width and longer height. The UI orientation of a landscape hardware display will have a longer width and a shorter height. It is possible to change UI rendering to support an orientation that does not match the physical hardware. This guide will help to illustrate the required changes.

Orientation setting is configured through MHC and the graphics Composer utilities; it is ultimately controlled by the Legato library and specific display controllers. No coding is required to configure the UI orientation for Microchip supported hardware.

LCC and GLCD integrated controller's orientation is managed in software through the Legato library. The software is configured via the Graphics Composer based on user settings. For external controllers, you will use MHC LE Display Driver component settings to manage orientation. In some cases you will need both MHC LE Display Driver components and graphics Composer to produce the desired UI display orientation.

Changes to orientation are not dynamic. These changes are not runtime accessible.

# MHC - Microchip Harmony Configurator

MHC, the primary tool used to configure a Harmony project, provides components and tools to configure the display configuration. These are:

* GFX Core LE component
* LE Display Driver components
* Graphics Composer UI designer

## GFX Core LE

The GFX Core LE component, located in the project graph, contains **Display Settings**. These settings define the physical layout of the display and its orientation; it is the factory setting of the display. Note: Do not change display settings when configuring UI orientation.

The following image illustrates a physical display of size 480x272 with default orientation of 0 degrees. This is considered a landscape WQVGA display.

![Microchip Technology](images/orient_gfx_core.png)

## LE Display Driver Components

LE Display Driver Components contain configuration settings for a variety of display drivers. There is a separate component for each integrated display driver supported.  The LE External Display Driver component a general component for a class of external display drivers. Today, this component supports orientation for ili9488 and SSD1963 display controllers. Configuring orientation all supported controllers are detailed in the how-to guides below. 

To set orientation via an LE Display Driver Component. Click the LE Display Driver Component. For example, the image below illustrates the Configuration Options for ili9488 External Controller Component. 

![Microchip Technology](images/orient_controller_components.png)

For specific configuration see the How-To guides below.

## Graphics Composer

Legato Graphics Composer provides software orientation support for UI designs using display drivers that have no orientation support. For example, the LCC and GLCD integrated controllers have no orientation support. Therefore, orientation changes are accomplished using Composer.

Composer also supports changing the touch input orientation. As the UI changes, the touch would also need to be aligned to respond to touch events.

To set orientation via graphics composer you will launch graphics composer. 

![Microchip Technology](images/launch_composer.png)

All settings can be found under **Project->Project Settings** menu option. You will use will the **Library Settings** and **Display Settings** options.

![Microchip Technology](images/orient_proj_settings.png)

Display settings define the orientation of the UI design relative to the default hardware representation.

![Microchip Technology](images/orient_display_settings.png)

Library settings define the software orientation of how the graphics is rendered. It also defines the software orientation of touch inputs. If your hardware supports UI and touch orientation, you may not need to use all of these settings.

![Microchip Technology](images/orient_library_settings.png)


# How-To Guides

The guides below demonstrate orientation configuration by leveraging an existing released application to illustrate how to transition from a default to a new orientation.

* [LCC Display Driver - 90 degree orientation](Setting-Orientation-LCC-Display-Driver)
* [GLCD Display Driver - 180 degree orientation](Setting-Orientation-GLCD-Display-Driver)
* [External Display Driver - 270 degree orientation](Setting-Orientation-External-Display-Driver)


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)