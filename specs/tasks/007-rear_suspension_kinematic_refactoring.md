Resolve https://github.com/storozhilov/tilto/issues/7

Throw away the current version of the rear suspension kinematic CAD model and create a new one which
is based on the front suspension kinematic CAD model. Rear suspension should have the same
orientation as the front one, not in the opposite directions as it is done for now. So update the
project doc respectively.

Instead of a steering output shafts there should be a drive shafts. On the outer end of the drive
shaft there should be a drive pulley.

Instead of a steering knukle the wheel axle must be rigidly secured to the arm. So there is no need
for the arm fork. A driven pulley should be somehow secured to the wheel hub. A drive belt is fitted
onto the pulleys.

Instead of an internal "rotation invertor" the differentials assembly should have an internal
full-fledged differential. The thrust from the motor is to be transmitted to the input gear of this
differential. Then, after differential the thrust comes to the drive shafts. Drive shafts rotate a
belt drives which in turn rotate the wheels.

There is no need to rotate rear suspension differentials assembly 25 degrees from the horizontal axe
as it's done in the from suspension, because there is no steering column here. So keep the
differentials assembly to be in a horizontal position.

Create a 2x2 mosaic animation displaying the rear suspension behavior in different cases, which is
similar to what is done for front suspension kinematic. Consider demonstrating a rotating wheels,
belt drive, shafts, gears, etc. during the entire animation.
