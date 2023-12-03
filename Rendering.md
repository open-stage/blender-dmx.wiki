## Rendering

### Beam

BlenderDMX is generating two styles of light output. The lense is rendered as an emitter material and the beam is rendered as a spot light.

The default 3D view viewport shading in Blender is Solid, you cannot see neither the emmiter nor the beam:

![Beam](./media/beam001.png)

In order to see the lense (emitter), you need to enable Material Preview:

![Beam](./media/beam002.png)

You can also see a "fake" beam cone by enabling the "Volume preview", but that is not a real beam:

> :information_source: BlenderDMX now allows for the Volume preview cones to be displayed on Non, only Selected or on All fixtures.

![Beam](./media/beam003.png)

To see the full volumetric beam, you need to use Rendered output and also enable the Volume box:

![Beam](./media/beam004.png)


### Beams

To enable the volumentric beam:

* Click Update Volume Box
* Check Disable Overlays
* Check Enable Volume Scatter
* Set Density to 0.02

(You can always tweak these settings to your liking)

![Volume](./media/volume.png)

### Volumetrics

(This is in right side panel, under Render)

* Set start/end to smaller values. This depends on camera, so you need to experiment. 
    * Start: 1m
    * End: 20m
* Tile size: 2px
* Samples: 128
* Distribution: 0.1

![Volumetrics](./media/volumetrics.png)

