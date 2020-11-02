In order to carry out [calibration](https://github.com/OpenPTrack/open_ptrack_v2/wiki/Calibration), you need to have a checkerboard. The checkerboard has to be made of squares with known dimensions. Furthermore, we recommend having an even number of squares in one direction and an odd number of squares in the other direction. The more numerous and bigger the squares, the better. 

You can generate a pdf of your checkerboard with your desired dimensions [here](https://calib.io/pages/camera-calibration-pattern-generator).


You will need the following parameters from your checkerboard: rows, columns, width of individual squares (cell_width), height of individual cells (cell_height). The width and height are measured in meters. 

The rows and cols parameters are defined by the number of chess **intersections** (i.e. the number of interior vertex points in a row and in a column), _not the number of squares along the edge of the checkerboard._ This is also the naming convention for checkerboards. So a 8X7 checkerboard has the parameters: rows = 8, cols = 7 but will actually have 9 squares along one edge of the checkerboard and 8 squares along the other. 

For example: 

![](https://github.com/OpenPTrack/open_ptrack/raw/master/docs/images/CheckerBoard_Origion.JPG?raw=true)

In the image above, the count of intersections in a row (along x-axis) 6, and the count of intersections in a column (along y-axis) is 5. 

Possible materials for your checkerboard include foam core (half-inch or thicker), Garboard or Aluminium Dibond. 