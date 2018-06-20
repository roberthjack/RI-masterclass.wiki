Open up Example 01.

## Working with samples

We can create a Pd patch that plays back samples. The first thing we need to do is to create a place to store the sample. This is the `[array]` that you can see at the top of the patch.

![PD-example1](https://github.com/roberthjack/RI-masterclass/wiki/Images/pd-example1.png)

We use the `[playAudioFile~]` block to playback a sample of our choice but first we need to tell the block where to put the sample and which sample to choose.

- First of all we need to tell the audio file player the name of the array where our sample will be stored. We can do this be clicking the message box with the name of the array (remember that you need to be out of edit mode to do this).
- We then need to tell it the name of the sample we want. If you look in the **SAMPLES** folder you will find a library of samples that you can choose from. Pick one just now and add it's name to the message box.
- Finally we can start and stop the file from playing by clicking the **Start** and **Stop** message boxes.