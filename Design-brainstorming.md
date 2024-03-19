KB x,y to drawing:
1. change y value from 0 at top to 0 at bottom y_android = height - y_kilter
2. change coordinates from absolute values to fractions of board dimension
3. in DrawScope try with fractions of canvas size
4. use Box Layout to add individual circles on top of board and make them clickable

offset limits: divide by zoom and check for pic size limits