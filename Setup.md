# Download & Install

First of all, make sure you have installed [Blender 3.0](https://www.blender.org/download/) or higher;
Then, download the addon `zip` file:

- **LATEST RELEASE (STABLE)**

   1. Download the [latest release](https://github.com/hugoaboud/BlenderDMX/releases/tag/v0.3.0-alpha) `dmx.zip` file

- **ROLLING RELEASE (UNSTABLE)**

   1. Download the [repository ZIP](https://github.com/hugoaboud/BlenderDMX/archive/main.zip) `BlenderDMX-main.zip` file
   2. Unzip it
   3. Rename the folder `BlenderDMX-main` inside it to `dmx`
   4. Zip it back, so you have: `dmx.zip/dmx/<contents>`

Finally:
   1. Open Blender
   2. `Edit > Preferences > Add-ons > Install`
   3. Pick the addon `zip` file

To enable the addon, go to `Edit > Preferences > Add-ons`, search for "DMX" and toggle the checkbox on.

![Install](https://i.imgur.com/Q1R0AzP.gif)

# Create New Show

After enabling the Addon, it shows up at the `3D View`, as a `DMX` tab on the right side, which shows a single panel:

![Create New Show](https://i.ibb.co/hFcndMw/blenderdmx-beta-setup1.png)

By clicking `Create New Show`:
- A new `DMX` collection is created on the Scene;
- DMX Data Structures are created on the Blender File;
- All DMX Panels are registered, offering full control of fixtures and channels;

When the Blender file is saved, all of the DMX data such as Universes, Fixtures and Addresses are stored with it. When you open the file, the DMX panels should already be available.

> :warning: Manipulating the `DMX` collection manually might corrupt the project file, be careful.

# Panel: Setup

![Setup Panel](https://i.ibb.co/wyzx7cT/blenderdmx-beta-setup2.png)

## Background

World background color.

This picker alters the World Shading, by directly altering the Color Node attribute.

## Volume

### Preview Volume

Display a semi-transparent cone representing the light beam of the current active fixture.

It works by enabling Blender's native `Show Cone` feature of Spot Lights.

### Disable Overlays

Don't display light-related overlays on the Viewport. Useful for scenes with dozens of lights.

### Create Volume Box

Create a box around the whole scene with a `Volume Scatter` shader, to simulate ambient fog/haze.

### Enable Volume Scatter

Toggle the visibility of the Volume Box.

### Density

Density of the `Volume Scatter`, basically the density of fog/haze in the room.