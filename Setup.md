# Create New Show

After enabling the Addon, it shows up at the `3D View`, as a `DMX` tab on the
right side, which shows a single panel:

![image](https://github.com/open-stage/blender-dmx/assets/3680926/b7b0e45f-e4f9-4f29-a55b-2ac1c5a3488b)

By clicking `Create New Show`:
- A new `DMX` collection is created on the Scene;
- DMX Data Structures are created on the Blender File;
- All DMX Panels are registered, offering full control of fixtures and
  channels;

When the Blender file is saved, all of the DMX data such as Universes, Fixtures
and Addresses are stored with it. When you open the file, the DMX panels should
already be available.

> :warning: Manipulating the `DMX` collection manually might corrupt the
project file, be careful.

# Setup

![image](https://github.com/open-stage/blender-dmx/assets/3680926/e4d53b9a-e9be-4201-b1ad-9d8fc001fe37)

## Background

A background color. This picker alters the World Shading, by directly altering 
the Color Node attribute.

## Volume

### Preview Volume

Display a semi-transparent cone representing the light beam of the current active fixture. 
It works by enabling Blender's native `Show Cone` feature of Spot Lights. This can be set to None, Selected fixtures and All fixtures.

### Disable Overlays

Don't display light-related overlays on the Viewport. Useful for scenes with 
dozens of lights.

### Create Volume Box

Create a box around the whole scene with a haze - a `Volume Scatter` shader, to simulate
ambient fog/haze.

### Enable Volume Scatter

Toggle the visibility of the Volume Box.

### Density

Density of the `Volume Scatter`, basically the density of fog/haze in the room. Default is 1.0, set it typically
to lower value, like 0.1

## Beam rendering

Read more about [how to render lighting beams](Rendering) in BlenderDMX.
