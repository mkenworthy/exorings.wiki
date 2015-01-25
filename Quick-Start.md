# A Quick Introduction to Exoring Fitting

Matthew Kenworthy, Leiden Observatory, 2015 Jan 22
Email: kenworthy@strw.leidenuniv.nl

## Requirements

The ring fitting routines are all written in Python.

Two Python modules required for the exoring modelling software are `scipy` and `astropy`

## Interactive Ring Fitting

The rings are fit using an interactive Python script, `disk_sim.py`.

To start the manual ring fitting, you specify an orbital velocity for
J1407b in metres/second using the `-s` switch, a ring model with the `-r`
switch and a disk orientation with the `-d` switch. When you quit the program,
the new ring model is written out to the filename specified with the `-o`
switch.

A good starting point with 33 km/s (33000. m/s) is shown below:

    python disk_sim.py -s 33000. -r 54220.65.try9.33kms.fits -d 54220.65.try9.33kms.fits -o 54220.65.try10.33kms.fits

When the program is started, a window with the light curve photometry
appears.  The x-axis is radius of the ring in units of days (Why days
and not kilometres? Because the radius of the star is the most uncertain
quantity in the modelling process) and the y-axis is transmission with 1
being clear and 0 being completely opaque.

Blue points represent the ingress of the star towards closest approach,
and red points represent the egress of the star.  The yellow line
represents the rings, and the red and blue lines represent the model
light curve due to the geometry of the rings and the size of the star.

If the model is an ideal fit to the data, the red curve should pass
through all the red points, and the blue curve should pass through all
the blue points.

To quit and write out the current set of rings, move the cursor to the
window where you started the program from and press the `Enter` key.
The latest ring solution is written out to `tmp.fits` every time a key is pressed. 

Zoom and pan around the plot using the buttons along the lower left hand
edge of the window. You can add, delete, or move ring edges in the ring
plot using three keys:

    a - add a ring
    d - delete a ring boundary to the right
    m - move the ring boundary to the current cursor position

Each time you press a key, diagnostic information is displayed in the
terminal window:

    393 points in time range 54190.00 to 54250.00
    number of photometric = 393 
    number of ring edges  = 36 
    number of DOF         = 356 
    chi squared           = 37415.54
    reduced chi squared  = 105.10
    BIC                  = 37630.60

The two most relevant quantities are the reduced chi squared and the BIC
(Bayesian Information Criterion). You should add and then move rings to
minimise the chi squared of the model to the light curve. We also have
an additional constraint that we'd like to minimise the number of rings
in the model, but this adds unwanted extra degrees of freedom into the
model. The BIC includes a penalisation factor for adding extra rings
into the model.

The goal is to find the model with the lowest BIC.

There are two additional commands:

    v - displays the ring model as a set of nested rings
    o - optimize the fit of the ring transmissions to the light curve

Optimization is a minimization of the chi squared using an Amoeba
simplex algorithm, and only the transmissions are adjusted. The
optimization will take a minute or so to run, and will refresh the
display when finished.

## Bored of the Rings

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

## The Exoring File Format

A model of an exoring system consists of the relative orientation of the
plane of the rings (the 'disk') with respect to the background star, and
the rings themselves. Each ring is specified by an outer radius and a
tau value, and is ordered sequentially in increasing radius.

These two blocks of data are stored in a single file. The
file format is known as the FITS format and is used commonly in
astronomical research. FITS files contain metadata in keyword/value
pairs and in binary tables. The disk orientation is stored in
keyword/value pairs and the rings in a binary table.

The read and write functions are in `exorings.read_ring_fits()` and
`disks.write_ring_fits()`


## Figures for the paper

The scripts for generating the plots in the paper are included along
with the commands listed below:

    python plot_fig3.py -d 54220.65.try9.33kms.fits -o fig3.pdf

    python plot_fig4.py -r 54220.65.try9.33kms.fits -s 33000. -o fig4.pdf

    python plot_fig5.py -r 54220.65.try9.33kms.fits -s 33000. -o fig5.pdf

    python plot_fig6.py -r 54220.65.try9.33kms.fits -s 33000. -o fig6.pdf


