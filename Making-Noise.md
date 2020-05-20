The mixer bot is a simple two-scene sound mixer. Sources are first added to the staging list (left side) and then transitioned with a crossfade to the live list (right side). Sets of sources can be saved as cues, which can be used to automatically fill the staging list with pre-configured sounds.

![The mixer](https://i.imgur.com/qqbsyix.png)

## Media Sources

The mixer is powered by ffmpeg, so basically anything that can be put into ffmpeg and output as a .wav will work (including videos). Additionally, the mixer has support for playing back YouTube videos.

Local files can be added by clicking on the "File" button, or dragged and dropped onto the staging area. YouTube videos can be added by clicking on the "YouTube" button and pasting the video URL.

If the files are loaded successfully, they will show a "Ready" message in the top left. If it says "Error" instead, you'll have to remove the file before being able to transition staging to live. Sources can be removed by clicking on the "x" button in the top left. Sources are looped by default, and loop can be toggled by clicking on the circular arrow button next to the "x". Volume for each source can be adjusted with the slider.

### A Note About Memory

Right now, this application requires a large amount of working memory (~2 GB for reasonable length audio files). The reason for this is that the uncompressed audio is held entirely in-memory. This is currently a limitation of the audio engine being used, and may be fixed at some point in the future. But for now, unless you have upwards of 16GB, I would not recommend importing hours long sources into this application.

## Saving Cues

