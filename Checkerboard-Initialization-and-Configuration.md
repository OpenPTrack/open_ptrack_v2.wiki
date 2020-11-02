In order to carry out [calibration](https://github.com/OpenPTrack/open_ptrack_v2/wiki/Calibration), you need to have a checkerboard.  

_Also, follow the instructions below carefully as improperly configured checkerboard parameters will currently cause the calibration process to just wait... for the right checkerboard. _

The checkerboard must 
* be made of squares with known dimensions,
* have an even number of black squares in one direction--this will form the x-axis--and an odd number of squares in the other direction, which will form the y-axis, 
* be printed on ridgid material, such as foam core (half-inch or thicker), Garboard or Aluminium Dibond. 

The more numerous and bigger the squares, the better, as long as the checkerboard is rigid.

You can generate a pdf of your checkerboard with your desired dimensions [here](https://calib.io/pages/camera-calibration-pattern-generator).

You will need the following parameters from your checkerboard to configure OPT: rows, columns, width of individual squares (cell_width), height of individual cells (cell_height). The width and height are measured in meters. 

Important:  The _rows_ and _cols_ values are *not* the count of rows and columns. The parameters are defined by the **number of chess intersections** (i.e. the number of interior vertex points in a row and in a column), _not the number of squares along the edge of the checkerboard._ 

For example, in the image below, the count of intersections in a row (along x-axis) is 6, and the count of intersections in a column (along y-axis) is 5, so the parameters are _rows_=6, _cols_=5.  

![](https://github.com/OpenPTrack/open_ptrack/raw/master/docs/images/CheckerBoard_Origion.JPG?raw=true)

