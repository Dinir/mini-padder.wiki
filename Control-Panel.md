A bit of detailed info for some sections of Control Panel.

# Fade-out

You can turn off the effect by emptying all the text boxes. It will internally assign `[0], [1], 0` as these values respectively.

Changing these values will cause the skin to refresh, displaying every part and starting the fade-out timer again.

# Export & Import

Saving an empty field will send `null` to their corresponding features, and the value won't be accepted by them.

# Import Custom Skin

Although drag and drop loading is implemented on the area, you can't drag files through an OBS interact window. Clicking anywhere will still bring the file select screen. 

After a custom skin is successfully loaded, you can copy its single text version from *Export & Import -> Custom Skin* and share it to other people.