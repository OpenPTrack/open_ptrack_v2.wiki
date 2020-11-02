In order to carry out [calibration](https://github.com/OpenPTrack/open_ptrack_v2/wiki/Calibration), you need to have a checkerboard.

The checkerboard must be made of squares with **known dimensions**. 

Furthermore, you must an even number of black squares in one direction, this will form the x-axis and an odd number of squares in the other direction, which will form the y-axis. (The more numerous and bigger the squares, the better, as long as the checkerboard is ridged.) 

You can generate a pdf of your checkerboard with your desired dimensions [here](https://calib.io/pages/camera-calibration-pattern-generator).

You will need the following parameters from your checkerboard to configure OPT: rows, columns, width of individual squares (cell_width), height of individual cells (cell_height). The width and height are measured in meters. 

Important:  The rows and cols values are *not* the count of rows and columns. The parameters are defined by the **number of chess intersections** (i.e. the number of interior vertex points in a row and in a column), _not the number of squares along the edge of the checkerboard._ A checkerboard with parameters rows = 8, cols = 7 but will actually have 9 squares along one edge of the checkerboard (forming the x-axis) and 8 squares along the other (forming the y-axis).   

For example: 

![](https://github.com/OpenPTrack/open_ptrack/raw/master/docs/images/CheckerBoard_Origion.JPG?raw=true)

In the image above, the count of intersections in a row (along x-axis) 6, and the count of intersections in a column (along y-axis) is 5. 

Possible materials for your checkerboard include foam core (half-inch or thicker), Garboard or Aluminium Dibond. 