# New Cameras.

I've added two new cameras. One (spherical3d) renders 360 degree over/under stereoscopic 3D images.
The other (spherical1803d) 180 degree over/under stereoscopic images. The spherical3d is suitable for collating into videos for use on youtube. Youtube doesn't support 180 degree at this time but other things do I'm told.

I've used over/under (aka top/bottom) as it's supported by the PSVR youtube app, and I believe the other options can use it too.

The camera's is used like this....

    camera {
      type spherical1803d
      eye    -0.754123 -340.443 73.6866
      target 1.17265 -29.155 59.1488
      up     0 0 1
      eyegap 10.0
    }

    camera {
      type spherical3d
      eye    -0.754123 -340.443 73.6866
      target 1.17265 -29.155 59.1488
      up     0 0 1
      eyegap 10.0
    }

The cameras behave like eyes focusing on a point, eyegap is equivalent to the IPD, the distance between the centres of each pupil. This will affect the percived scale of the scene. The target co-ordinates are the focal point of the eyes, and will be front and centre when viewing the image.

I've put an example scene in the examples folder, aliens_shiny_180.sc.gz .