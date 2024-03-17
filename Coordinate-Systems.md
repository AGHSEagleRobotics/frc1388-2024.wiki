# Coordinate Systems

Coordinate systems are an important aspect of having the robot navigate the field.
Coordinate systems impact driver controls, autonomous programs, vision tracking, etc.
The FRC Control System](https://docs.wpilib.org/en/latest) documentation has a good overview of some of the conventions used and implications of [Coordinate Systems](https://docs.wpilib.org/en/latest/docs/software/basic-programming/coordinate-system.html).

This document describes the conventions used by Eagle Robotics.

## Robot Coordinate System

The robot coordinate system is relative to the robot itself, without regard to the position or orientation (pose) of the robot on the field.

Our robot will follow the [WPILib coordinate system](https://docs.wpilib.org/en/latest/docs/software/basic-programming/coordinate-system.html#wpilib-coordinate-system) (North-West-Up).
+X axis is the front of the robot, +Y axis is to the left of the robot, and +Z axis is up.

## Field Coordinate System

[Field coordinates](https://docs.wpilib.org/en/latest/docs/software/basic-programming/coordinate-system.html#field-coordinate-systems) can be specified as an absolute system (fixed) relative to the field, or relative to the alliance color.
As this year's game has a mirrored field, we have chosen to use an [absolute field coordinate system](https://docs.wpilib.org/en/latest/docs/software/basic-programming/coordinate-system.html#always-blue-origin).
In this coordinate system, the field can be viewed from above with the blue driver station on the left and red driver station on the right.
The origin is then at the lower left corner of the field.
This is the convention used by various FRC documents, path planning software (e.g. Choreo), Limelight pose estimation, etc.

## Implications of Using a Fixed Coordinate System

Using an absolute field coordinate system with a mirrored field means that anything that many things will need to take the alliance color into account, as the coordinate system will appear to be mirrored relative to the red alliance station.

### Robot orientation

The robot's coordinate system isn't directly affected by the choice of field coordinate system.
However, the robot's position and orientation on the field (pose) are directly affected.
Since the robot is aware of its orientation (rotation) for driver controls, and its orientation and position for odometry, the robot will need to have its position and rotation set relative to the _field_ rather than to the robot itself.
For example, the robot's starting pose is relative to the field, not to the robot, and is thus not fixed.

### Robot pose

The robot's pose is maintained by odometry, which is augmented by pose estimation using AprilTags.
The odometry must align with the field absolute coordinate system.
This simplifies Limelight AprilTag pose estimation by making the coordinate system independent of alliance color.

### Driver controls

Drivers will want driver-perspective controls for a holonomic (e.g. swerve) robot.
When the driver moves the control stick "up", the robot should move away from the driver.
Driver perspective controls imply that the robot must know whether the driver is on the red or blue end of the field, and adjust controls for the driver perspective accordingly.

### Autonomous programs

Autonomous programs may be implemented relative to the robot's coordinate system or relative to the field.
An example of a robot-relative autonomous program is:  shoot > move forward > shoot.
An example of a field-absolute autonomous program is:  shoot > move toward a specified point on the field > shoot.

Autonomous programs of any type may need to be aware of the alliance color.
A robot-relative program may need to know whether to turn right or left depending on the alliance color.

Field-absolute autonomous programs can be specified relative to the blue alliance (since the field origin is on the blue end of th field), and then adjusted to account for the red alliance.
Path planning software generally will allow for this adjustment.
Other field-absolute autonomous commands or programs (e.g. DriveToPoint) will need to account for the mirrored coordinates when the  robot is part of the red alliance.

### Alliance color selection

The alliance color affects numerous things, as noted above.
The alliance color is generally _not_ known when the robot code starts, and thus can (or will) change at some point.
The alliance color is usually known prior to enabling the robot (especially when connected to FMS), but good practice is to assume that the alliance color is not fixed and can be changed at any time.
(For example, when not connected through FMS, the Driver Station software can change the alliance color.)
Thus, code that depends on the alliance color should check every loop iteration rather than only at initialization.