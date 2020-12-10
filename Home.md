### Demo 1 – Convert a tactile map

Goto http://touch-mapper.org/ . Click "Create tactile map" and download the STL file:

![touch mapper page](wiki/touch-mapper.png)

Next, run stl2ngc:
```bash
cat touchmapper.stl | stl2ngc > touchmappper.ngc
```

Preview the G-Code file ```touchmappper.ngc``` with [CAMotics](http://camotics.org/):

![CAMotics](wiki/camotics.png)

See [Video](https://www.youtube.com/watch?v=ldCAnd6YzOU). Run ```touchmappper.ngc``` on your CNC and add some colors:

![tactile map](wiki/touch-mapper.jpg)

**Update** June, 2016: You might also give a try to https://grid.space/ , a web browser based CAM software, which can convert STL files to G-Code for 3D printing, laser cutting and CNC milling.

**Update** December, 2020: [Kiri:Moto](https://grid.space/kiri/) has a fully featured CAM mode which includes the ability to animate milling operations.

![kiri:moto contouring](https://storage.googleapis.com/static.grid.space/kiri/kirimoto-contouring.png)