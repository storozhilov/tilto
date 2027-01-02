Add a _ring bevel pinion_ (AKA _ring gear_). We ignore pinion teeth-related
details for now. So on a CAD model this ring bevel pinion should be displayed
as a hollow truncated cone which axis is same as the drive shafts axis.

The diameter of the hole in a trancated cone should be equal to the internal
diameter of the `Drive_Diff_CarrierBody.CarrierRingBore` element.

The slanted surface of the ring bevel pinion's truncated cone must touch the
slanted surface of the drive input bevel's truncated cone **along a straight
line**. This is a very important requirement.

The top diameter of the truncated cone should be equal or greater than
the outer diameter of the `Drive_Diff_CarrierBody.CarrierRingBore` element.

The top base of the cone should be secured to the left side of the
`Drive_Diff_CarrierBody.CarrierRingBore` element - this is how it generally
done in standard automotive differentials.

The lateral/slanted surface of the truncated cone must be in contact with the
drive input bevel pinion (possibly `Drive_Input_GearBody.Drive_Input_Pinion` element).
Drive input bevel pinion should not have a lug. Move the lug to the drive input shaft.

Perhaps this would require to modify an outer _rotation inverter_'s bevel
pinions' dimensions to provide more space for the ring bevel pinion - this is
up to you.
