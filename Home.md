### Example 1 - tactile map

Goto http://touch-mapper.org/ . Click "Create tactile map" and download the stl file:

![touch mapper page](wiki/touch-mapper.png)

Next, run stl2ngc:
```bash
cat touchmapper.stl | stl2ngc > touchmappper.ngc
```

Preview with CAMotics:

![CAMotics](wiki/camotics.png)