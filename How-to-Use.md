1. [Load Mini Padder](#load-mini-padder)
2. [Adjust Dispay Size](#adjust-display-size)
    - [Crop Values](#crop-values)
3. [Use Control Panel](#use-control-panel)

---

# Load Mini Padder

![Browser Properties]

Make a browser source, put the address of the [hosted webpage] (you can put your own if it's hosted in local), and the size. Recommended Width and Height is 1048 × 600.

Personally I enable `Shutdown source when not visible` so the browser source won't be taking the computer resource when it's not shown on the video.

# Adjust Display Size

![Crop: Transform]

Right click the source, select *Transform -> Edit Transform...* and crop off outside of the intended display area. Control Panel will show you the crop values for single gamepad or all gamepads. Refer to the next section for crop values for 2 or 3 gamepads.

After cropping, change the size of the bounding box to your preference. Aspect ratio of one gamepad is 16:9.

**Do NOT alter the Size of a browser capture in its Transform window** unless you know what change you're making.

## Crop Values

![Crop Values]

# Use Control Panel

To make a change using the control panel, right click the source and select *Interact*.

---

# Cropping via the Filter

![Crop: Filter]

Alternatively you can crop using the crop filter instead, which has a pro and a con:

- The crop setting will be carried over when you copy the source via reference. Transform properties of a source don't carry over to its reference copy, unless you copied a group the source is included.
- You can't access the control panel while the crop filter is active. You have to turn it off when making changes, and it will be shown on the video.  
  And you know... it's very easy to forget making a change that reverts a temporary change you made, while streaming. How many times did you realize too late that the mic was still muted, or the scene was not changed?

---

Crop value numbers in the drawing: Expression by [Eeve Somepx](https://somepx.itch.io).



[hosted webpage]: https://dinir.github.io/mini-padder/

[Browser Properties]: https://raw.githubusercontent.com/Dinir/mini-padder/master/image/wiki/howtouse-browsercapture.png
[Crop: Transform]: https://raw.githubusercontent.com/Dinir/mini-padder/master/image/wiki/howtouse-cropviatransform.png
[Crop Values]: https://raw.githubusercontent.com/Dinir/mini-padder/master/image/wiki/howtouse-cropvalues.png
[Crop: Filter]: https://raw.githubusercontent.com/Dinir/mini-padder/master/image/wiki/howtouse-cropviafilter.png
