# Motivation
Our waypoint calculation relies on many assumptions about our camera and planes orientation. We assume that our camera is perfectly aligned to face straight downward, and we assume that pixel offsets translate cleanly into real life offsets. 

This assumption is not observed in the real world. Our camera is unlikely to be perfectly aligned, and each camera will have its own intrinsic geometry (think focal length, lens distortion). 

If we ignore all of that, then “the object is 20 pixels to the right of center” does not actually mean “the object is 1 meter east of center.” It’ll be biased and this bias can be significant. 

To address this, we require some sort of calibration. We must account for the cameras intrinsics.

## One solution to this
We can use a checkerboard pattern (such as an AprilTag, ArucoTag) to address this. These are checkerboard like patters which have been designed with calibration in mind, and they should (in theory) be exactly what we need to correct our pixel readings.

## Why we use it
The calibration process needs two things:
You give OpenCV a big list of those pairs from many different views, and it solves for fx, fy, u0, v0, and lens distortion.
1. Points in the real world whose 3D arrangement we know (x, y, z=0 (flat paper)). This list is the same for each photo given that the boards geometry doesn't change. 
2. Where those same points land in the image (pixel, only x and y). This is calculated by OpenCV.

A checkerboard gives us a bunch of sharp corners (the square intersections). Those corners are easy for OpenCV to detect with high accuracy, and live on one perfectly flat plane (the paper) and their spacing is known.
So we can say, given a checkerboard pattern of ixj squares:
In the real world, corner (i,j) is at (i * square_size, j * square_size). We map this out for each square in our checkerboard.
In the image, that same corner appears at pixel (u, v). 

You give OpenCV a big list of those pairs from many different views, and it solves for:
* (fx, fy) which tells us how pixel displacement corresponds to angular displacement
* a true value of (u0, v0)
* Lens distortion (how the camera "warps" pixels, especially pixels on the outskirts of the FOV).
NOTE: for more concrete definitions on what these variables represent, refer to the waypoint design wiki page in this repos wiki.

This information will get mapped into a corrective matrix. This matrix will be applied to each pixel value we read from our program, and will translate it to be closer to its real world positioning.
Now when our model/program says “the target's center is at pixel (u, v),” we don’t just trust raw (u, v).
We:
subtract the calibrated center (u0, v0),
scale by fx / fy.
UNFINISHED
