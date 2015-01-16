If you're having issues with long indexing times, and you're willing to put in a bit of manual work for every file you want to use, you can somewhat circumvent the issues by splitting out parts of your video without having to do any encoding. This guide tells you how.

Begin by installing [mkvtoolnix](http://www.fosshub.com/MKVToolNix.html), then launch the mkvmerge GUI.

Drag and drop your input file to the window to load it.

![drag and drop](http://i.imgur.com/30J4Ga6.png)

Proceed to the Global tab, and look at the Splitting section.

![splitting](http://i.imgur.com/A0Ox7SK.png)

You'll want to set the mode setting to `split by parts based on timecodes`.

Now, open your video in your favourite media player. Find the part of the movie you want to use, then write the time into the "parts" field.

It should be formatted kind of like `00:55:17.938-00:57:30.933`

Put the output somewhere where you'll easily be able to find it, then press Start muxing. It shouldn't take very long (less than a minute).

Next, use this split part as your input file in WebM for Retards.