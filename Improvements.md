# Bored of the Rings

Many researchers who deal with optimization problems will be throwing
their hands up in disgust at this point, and quite rightly so. Amoeba is
dumb and slow, but it gets the job done in a reasonably robust manner
and I wanted to just get on with finding ring solutions.

I highly encourage you to implement your own ring fitting routine (or
collaborate with me) and please let me know how you get on! I'd be happy
to hear of any successes (and failures) that you discover.

My comments on trying to write an optimizer:

* There are many, many local minima and saddle points in this space. I
tried allowing the radii of the rings to be adjusted by the optimizer,
but it ran off immediately into some really odd parts of the parameter
space. It's difficult to get it to stay in what seems an 'obvious' ring
location.

* There's no implementation to automatically add or subtract rings in
the fit. I don't have a clear understanding of how to weight the
contributions of the chi squared of the rings with the number of rings
in the model.  Calculating the BIC was my first move in this direction.

* The disk geometry is not optimised simultaneously with the rings. It
turns out that the ring geometry is pretty well decoupled from modest
changes in the disk geometry, so it works but should be done properly.
