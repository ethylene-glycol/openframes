# OpenFrames Design Guide
There really isn't a ton to making an OpenFrames device.

In fact, I usually start by ensuring my reference picture or render is scaled to 456 ppi, then scaling a box that touches each edge of the phone. I adjust the radius until it looks right. Radius is independent of corner smoothing, so be sure to review the Continuous Curvature Guide below. Then I duplicate the shape and repeat for the screen bezel and screen area.

Then I cut out the screen area from the outer frame and screen bezel, leaving only the frame.

Lastly, I add any cameras or buttons, sample colors from the manufacturer's website, and export the files.

Don't worry if you don't get the "feel" perfect. I'll fix it if needed.

## Buttons and secondary elements
All buttons and secondary elements (e.g., hinges) should be colored at 82% of the original brightness.

You can do this in a few ways:
- Multiply the R, G, and B values by 0.82.
- In HSV, multiply the value by 0.82. Do not subtract 18 percentage points; that gives a different result.
- In Figma, add a second fill above the original fill: a #000000 overlay at 18% opacity.

If a device has three or more distinct feature levels, darken each successive level by 18% relative to the previous level.

## Continuous Curvature Guide
Often used by Apple, continuous curvature is a great way for manufacturers to make their devices (and, in Apple's case, UI) look really good. Unfortunately, it can be hard to create in many programs; Figma has this functionality built in.

To read more about the specifics, see [Parametric continuity on Wikipedia](https://en.wikipedia.org/wiki/Parametric_continuity). The basic idea is to smooth the device's flat edge into the curved corner, rather than having it stay flat and then turn abruptly. I promise it makes a difference. Here are the guides by manufacturer:

### For Apple devices
Generally, Apple devices (and UI) use 60% corner smoothing. Luckily, Figma labels this "iOS," so it's easy to find.

### For Google phones
To my knowledge, Google doesn't publish the exact curvature used for its phones, but I've found that 20% corner smoothing looks best.

## (RED)
You might notice that I include (PRODUCT)RED versions of Apple products that don't actually have an official (PRODUCT)RED release. This is mostly because I think the color looks good, I support the cause behind it, and I kind of wish Apple had never stopped making red iPhones.

If you're making an OpenFrames PR for an Apple device, you don't have to go out of your way to make a (PRODUCT)RED version, but if you do, keep this in mind:

### If the iPhone has an official (PRODUCT)RED release
Please color the phone with its exact official red color from Apple's website.

### If the iPhone does not have an official (PRODUCT)RED release
Please color the phone with the hex code #DE1530 for consistency with the rest of the unofficial (PRODUCT)RED frames.