### Example 1 - convert a tactile map stl to gcode

Goto http://touch-mapper.org/ . Click "Create tactile map" and download the stl file:

![touch mapper page](wiki/touch-mapper.png)

Next, run stl2ngc:
```bash
cat touchmapper.stl | stl2ngc > touchmappper.ngc
```

Preview ```touchmappper.ngc``` with CAMotics:

![CAMotics](wiki/camotics.png)

Colored tactile map:

![tactile map](wiki/touch-mapper.jpg)
