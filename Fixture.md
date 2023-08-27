# GDTF

General Device Type Format (GDTF) is a business standard for defining Lighting
Fixtures.

A GDTF Profile includes 3D Models, information about Geometry, DMX channels,
Color Wheels and a lot of other properties a Lighting Fixture might have.

## `v1.0` added the following possibilities:

### 🪄 New Features:
- Load glTF models
- Initial Zoom support
- Initial ColorSub_C/M/Y support
- Pigtail settings
- Show DMX channel count in list of DMX Modes
- Live DMX Table
- Pixel Control
- Initial MVR support
- Initial sACN support

### 🪲 Bugfixes:
- Render method moved to a Timer, to avoid segfaults
- Avoid running atexit handler
- Improved error handling
- Fix crash when loading DMX Macros
- Fix ColorAdd_R/G/B support
- Improved error handling
- Fix off-by-one error of ArtNet

### 🔨 Technical Improvements:
- Improved pygdtf library
- Improved logging
- Refactored model loading


`v0.5` is currently able to:
- Assembles a dynamic fixture object from a GDTF profile, either from
  primitives or custom models
- Parse `Dimmer`, `ColorAdd_R`, `ColorAdd_G`, `ColorAdd_B`, `Pan` and `Tilt`
  parameters
- Parse `Lamp Power` and `Beam Angle` parameters

`v0.5` is currently **not** able to:
- Assemble fixtures with multiple Heads
- Parse and use `Color Wheels`

## Download and Build Profiles

The [GDTF Share](https://gdtf-share.com/) contains profiles from multiple
brands, as well as profiles built by the community.

There's also a [GDTF Builder](https://fixturebuilder.gdtf-share.com/) available
for creating and editing GDTF Profiles.

# Fixture

![Fixture Panel](./media/blenderdmx-beta-fixture1.png)

The `Fixture Panel` selection is synced to the Viewport.

If you delete a fixture on the Viewport, it is deleted from the DMX show as
well.

## Add Fixture

![Add Fixture Menu](./media/blenderdmx-beta-fixture2.png)

- **Name:** Name of the Fixture. Should be unique on the show.
- **GDTF Profile:** Select the GDTF Profile from the BlenderDMX library.
- **DMX Mode:** Select the DMX Mode of the selected GDTF Profile.
- **Universe:** DMX Universe of the Fixture. It should exist on the `DMX >
  Universes Panel` in order for DMX to work properly.
- **Address:** DMX Address of the Fixture.
- **Gel Color:** A subtractive color filter applied to the lamp color. Useful
  for mimicing white balance on lamps.
- **Units:** How many fixtures should be created.

## Edit Fixture

When editing, if a single Fixture is selected, the Edit Menu works exactly like
the Add Menu, without the `Units` parameters.

![Edit Single Fixture](./media/blenderdmx-beta-fixture3.png)

If multiple fixtures are selected, there are a few differences:

![Edit Multiple Fixture](./media/blenderdmx-beta-fixture4.png)

- **Name:** If you keep the `*`, it keeps fixture names. Otherwise, it appends
  an integer index to the end of the given name for each fixture being edited.
- **GDTF Profile:** If you don't select anything, features remain the same.
  Otherwise, it replaces every selected fixture with the selected profile.
- **DMX Mode:** Same as GDTF Profile.
- **Universe:** Same as GDTF Profile.
- **Address:** The addresses are set starting at the first selected Fixture,
  and growing according to the fixture footprints.
- **Gel Color:** Same as GDTF Profile.
