Pure Data (also called Pd) is a programming language where code is written by connecting blocks together to build up a set of instructions. It's an opensource program, which means it's free to download and you can even install it at home by visiting the [Pure Data site](https://puredata.info/).

# 1. Open the Pd Application.

The application icon looks like this:

![PD-icon](https://github.com/roberthjack/RI-masterclass/wiki/Images/pd-icon.jpg)

It will launch a window that looks like this:

![PD-console](https://github.com/roberthjack/RI-masterclass/wiki/Images/pd-window.jpg)

This window is the console where any error messages from Pd or messages you create in your program will be printed.

# 2. Start a new Pd patch

Programs that you write in Pd are called patches. Go to **File -> New** to open a window that looks like this:

![PD-console](https://github.com/roberthjack/RI-masterclass/wiki/Images/patch-window.jpg)

# 3. Coding in Pd

The main way we code in Pd is by connecting blocks together. There are three important blocks that we will use today.

To edit a patch in Pd we need to enter **edit mode**. You can do this by going to **Edit -> Edit Mode** or by using the shortcut **ctrl + e**.

## The object block

To create an object you can either go to **Put -> Object** or use the shortcut **ctrl + 1**. Create the following object:

![PD-headphones](https://github.com/roberthjack/RI-masterclass/wiki/Images/pd-object-headphones.png)

This object is where we get the audio output from that we'll listen to through our headphones, but just now there is nothing connected to it. Let's add a tone to check everything is working.

![PD-osc](https://github.com/roberthjack/RI-masterclass/wiki/Images/pd-osc.png)

You should now hear a tone playing through your headphones. If you do not here anything then go to the console window and make sure that the check box next to DSP is ticked.
