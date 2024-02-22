<p align="center">
  <img src="https://github.com/open-stage/blender-dmx/assets/3680926/c7a8e6c5-786f-4f7b-88f5-374b8cb9e51e" />
</p>

## Welcome to BlenderDMX!

A DMX visualization tool inside <a href="https://blender.org">Blender</a>, designed to offer a free, easy and fully packed solution for Lighting Designers. Device definition is based on <a href="https://gdtf-share.com">GDTF Specification</a>, utilizing the Fixture library on <a href="https://gdtf-share.com">GDTF Share</a>. GDTF import is based on <a href="https://github.com/open-stage/python-gdtf">pygdtf</a> - Python GDTF library, <a href="https://gdtf-share.com">MVR</a> scene import is based on <a href="https://github.com/open-stage/python-mvr">pymvr</a> - Python MVR library. For more GDTF/MVR resources and news see <a href="https://gdtf.eu">GDTF.eu</a>.

## Usage and Features

- BlenderDMX allows loading lighting fixture's definitions from [GDTF](GdtfFixture#gdtf) and also loading of complete scenes from [MVR](GdtfFixture#mvr).
- Fixture's manipulation can be done internally in Blender or externally via [[DMX]] like [[ArtNet]] or [[sACN]].
- External [[DMX]] or internal [[Programmer]] state can be recorded into Blender's timeline via [Keyframes recording](Keyframe-Animations-Recording).
- BlenderDMX also offers dedicated [DMX driver for Blender](DMX#blenderdmx-dmx-driver-for-blender) to control any Blender property via external DMX signal.

## Manual

This wiki provides initial information about [[Installation]], [[Setup]] and [usage](Fixture) of BlenderDMX. See navigation menu on the right (or at the bottom on mobile) with chapters for each topic.

## Motivation

A word from Hugo Aboud, the initial creator of BlenderDMX:

"As a Lighting Designer myself, I have always wanted a free DMX Visualizer
capable of raytracing. The real-time results of commercial visualizers are cool
for programming the dynamics, however there's usually no option to make it
photorealistic."

BlenderDMX offers both possibilities: `Eevee` real time renderer offers the
dynamics, while `Cycles` offers stunning photorealistic results.

![](https://i.ibb.co/rvpKYxB/render-eevee-7.png)

[gobo.webm](https://github.com/open-stage/blender-dmx/assets/3680926/0cb703b3-2234-49f3-a5d3-dd1bbd694b29)

## Contributing

Help with coding and Blender is much appreciated! There are currently two main branches of development:

* [Main branch](https://github.com/open-stage/blender-dmx/tree/main), with working version of BlenderDMX of 1.x, which is still being actively developed. Fixing bugs and contributions should go here.
* [Development branch](https://github.com/open-stage/blender-dmx/tree/development), which has been now stalled for months. Long term thinking and eventual redesign should go here. Key differences to v1.x:
    - The whole system has been redesigned to be more modular. 
    - When importing geometries, `Parent` is now used. This ensures that child
          geometries have correct rotations (biggest downside of the 1.x version
    - We need to improve parsing, right now, Geometry References are ignored.

## Help, support and donations

### Documentation

If you like to help with documentation, you can edit the wiki either directly or you can the wiki git repo.

#### Images in the wiki

You can paste images directly into the wiki web editor and images will be linked correctly. You can also add images via the git repo, use the folder `media`. Do not link images from imgur and so on, they will disappear over time. 

### Donations

Initially, Hugo put a donation link here. We keep it below for Hugo, if you like to support him. Be aware that this is not supporting this project itself. Thank you.

I've put months of effort into this project, and it will always be free and
open source. If it helps you, please consider donating:

- Fiat: [![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/donate/?hosted_button_id=K2DRRKRFE583J)
- Bitcon (BTC only): 1BApp5s16pEPk5oECtJJ7G8iYmbj7r2YrG
- NFTs (Tezos): https://hicetnunc.art/lisorius

Thank you.
