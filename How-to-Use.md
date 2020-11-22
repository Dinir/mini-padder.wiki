**[한국어](./사용법)**

---

1. [Load Mini Padder](#load-mini-padder)
2. [Adjust Dispay Size](#adjust-display-size)
    - [Crop Values](#crop-values)
3. [Start Using](#start-using)
4. [Use Control Panel](#use-control-panel)
5. [Use Custom Skins](#use-custom-skins)

---

# Load Mini Padder

![Browser Properties]

Make a browser source, put the address of the [hosted webpage] (you can put your own if it's hosted in local), and the size. Recommended Width and Height is 1048 × 600.

Personally I enable `Shutdown source when not visible` so the browser source won't be taking the computer resource when it's not shown on the video.

# Adjust Display Size

![Crop: Transform]

Right click the source, select *Transform -> Edit Transform...* and crop off outside of the intended display area. Control Panel will show you the crop values for single gamepad or all gamepads. Refer to the next section for all possible crop values.

After cropping, change the size of the bounding box to your preference. Aspect ratio of one gamepad is 16:9.

**Do NOT alter the Size of a browser capture in its Transform window** unless you know what change you're making.

## Crop Values

![Crop Values]

# Start Using

Make any input from your connected controller to see the display working. If your controller has a standard mapping and shown as the type of the controller it is on the screen, you're all set!

To change the mapping or the skin of the controller, take a time to look at the control panel.

# Use Control Panel

To make a change using the control panel, right click the source and select *Interact*.

You can [remap the buttons][Input Assignment] of your controller, change deadzone thresholds, skins for the connected controllers, display width of gamepads, and [fade-out effect duration][Fade-out].

When remapping the buttons, press the button that looks similar to the button shown on the screen, and press the button you set as 'A' to skip when it's not there. Press 'B' button or click the button with the gamepad name to abort.  
__When assigning a joystick, check which type of input the stick is set to. It's either Left Stick, Right Stick, or D-pad.__ While assigning, you can move the stick for only the corresponding type, and skip the others.

Skin is assigned by the ID of controllers. Therefore you can't set different skins to multiple controllers of the same kind.

[Input Assignment]: ./Control-Panel#input-assignment
[Fade-out]: ./Control-Panel#fade-out

# Use Custom Skins

Since 18 September 2020, I am trying to use the Issues board for sharing custom skins. Check out the [custom skins in the board][Custom Skins].

Download `Single File` upload of a skin you want to try.

You can feed the custom skin to Mini Padder in two ways:

![Import Custom Skin]

1. Change the file extension to `json`, and upload it in `Import Custom Skin`. You can keep single files of custom skins and load one of them to change the currently loaded custom skin.
2. Copy the entire content of the file, and paste it into `Export & Import` -> `Custom Skin` (if OBS Browser brings back the support for clipboard).

If you make a custom skin, feel free to upload it to the board as well. Read [this pinned issue][Custom Skins Notice] to learn more.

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
[Import Custom Skin]: https://raw.githubusercontent.com/Dinir/mini-padder/master/image/wiki/howtouse-importcustomskin.png
[Crop: Filter]: https://raw.githubusercontent.com/Dinir/mini-padder/master/image/wiki/howtouse-cropviafilter.png
[Custom Skins]: ./../issues?q=label%3A%22custom+skin%22+is%3Aclosed
[Custom Skins Notice]: ./../issues/9