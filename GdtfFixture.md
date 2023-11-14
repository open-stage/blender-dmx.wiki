# GDTF

General Device Type Format (GDTF) is a business standard for defining Lighting
Fixtures.

A GDTF Profile includes 3D Models, information about Geometry, DMX channels,
Color Wheels and a lot of other properties a Lighting Fixture might have.

## GDTF Share Integration in Blender

GDTF files can be downloaded directly from Blender:

* Register a free account on [GDTF Share](https://gdtf-share.com/) 
* Fill in username and password into Blender-DMX addon preferences

![Preferences](./media/preferences00.png)

![Preferences](./media/preferences01.png)

![GDTF Share integration](./media/gdtf_integration.png)


## Download and Build Profiles

The [GDTF Share](https://gdtf-share.com/) contains profiles from multiple
brands, as well as profiles built by the community.

There's also a [GDTF Builder](https://fixturebuilder.gdtf-share.com/) available
for creating and editing GDTF Profiles.

## Supported GDTF features:

### v1.0.1

* Improved MVR import:
  * Import Focus Points and Fixture Color
  * Import Scene Objects
  * Import Trusses
  * Handle incomplete MVR files
* Enable camera selection
* Process deeper GeometryReference trees


## v1.0.0

- Load glTF models
- Initial Zoom support
- Initial ColorSub_C/M/Y support
- Pigtail settings
- Pixel Control
- Initial MVR support
- Fix ColorAdd_R/G/B support
- Refactored model loading


### v0.5
- Assembles a dynamic fixture object from a GDTF profile, either from
  primitives or custom models
- Parse `Dimmer`, `ColorAdd_R`, `ColorAdd_G`, `ColorAdd_B`, `Pan` and `Tilt`
  parameters
- Parse `Lamp Power` and `Beam Angle` parameters
