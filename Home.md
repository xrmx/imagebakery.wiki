## Random notes

Shrinking the raspbian default image ~~~fails with: https://github.com/RevolutionPi/imagebakery/issues/1~~~ *has been fixed*

Customizing the raspbian lite image fails because there's not enough space for the kernel built from https://github.com/RevolutionPi/kernelbakery.

Branch with changes that let build on x86 with qemu-arm-static instead of on an arm devices and other things here:
https://github.com/xrmx/imagebakery/tree/qemustatic


