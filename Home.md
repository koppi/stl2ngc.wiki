### Demo 1 – Convert a tactile map

Goto http://touch-mapper.org/ . Click "Create tactile map" and download the STL file:

![touch mapper page](wiki/touch-mapper.png)

Next, run stl2ngc:
```bash
cat touchmapper.stl | stl2ngc > touchmappper.ngc
```

Preview the G-Code file ```touchmappper.ngc``` with [CAMotics](http://camotics.org/):

![CAMotics](wiki/camotics.png)

[Run](https://www.youtube.com/watch?v=ldCAnd6YzOU) ```touchmappper.ngc``` on your CNC and add some colors:

![tactile map](wiki/touch-mapper.jpg)
