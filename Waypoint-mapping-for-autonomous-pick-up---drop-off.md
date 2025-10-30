### Motivation
We suspect that managing our planes control surfaces explicitly will be error prone and ineffective.
We require an alternate method of visual servoing.
This document highlights, at a high level, how we would implement the waypoint mapping technique for autonomous objectives.
### What we must do, at a high level
1. Define the geometry: how pixels in the camera map to real world offsets on the ground. Use this mapping to determine object position relative to aircraft position. 
2. Turn that ground offset into a new lat/long waypoint directly above the target.
3. Send that waypoint to ArduPilot in flight (in guided mode, most likely) over MAVLink. ArduPilot can already accept target positions using SET_POSITION_TARGET_GLOBAL_INT + guided movement and will try to fly there autonomously. 
4. Perform this logic in a loop so the aircraft keeps inching closer to waypoint until it's centered over the object. 

## Define the geometry:
### Assumptions: 
* Our camera is pointing directly downwards
* We have an accurate reading of height from our baraometer (might need to do some extra computation depending on what the barometer is actually reading)

### Variable definitions: 
Camera pixel coordinates:

(u, v) is the pixel coordinate of the detected object's center (middle of the bounding box). 
ex: 1280×720 image,
u = x coordinate in pixels, increasing to the right
v = y coordinate in pixels, increasing downward.

(u0, v0) is the pixel position of the middle point in the image. This will be the reference point to which we will compare (u, v) in order to determine objects offset.
ex: 1280x720 image,
u0 = 640
v0 = 360
(Note that it is unlikely that our lens will be perfectly centered pointing down. So these values might be slightly off, we can do some calibration to correct them, such as using an April tag)

Camera intrinsics (pinhole model):
Focal length in pixels: fx, fy.
These come from camera calibration. fx = F * (px_per_mm_x), etc.
Vehicle local ground frame: let's call it NED (North-East-Down), because that's what ArduPilot uses internally for local offsets and also in MAVLink position target messages like SET_POSITION_TARGET_LOCAL_NED. ArduPilot can accept target positions in both local NED and in global lat/lon via SET_POSITION_TARGET_GLOBAL_INT.

