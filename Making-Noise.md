The mixer bot is a simple two-scene sound mixer. Sources are first added to the staging list (left side) and then transitioned with a crossfade to the live list (right side). Sets of sources can be saved as cues, which can be used to automatically fill the staging list with pre-configured sounds.

![The mixer](https://i.imgur.com/qqbsyix.png)

## Media Sources

The mixer is powered by ffmpeg, so basically anything that can be put into ffmpeg and output as a .wav will work (including videos). Additionally, the mixer has support for playing back YouTube videos.

Local files can be added by clicking on the "File" button, or dragged and dropped onto the staging area. YouTube videos can be added by clicking on the "YouTube" button and pasting the video URL.

If the files are loaded successfully, they will show a "Ready" message in the top left. If it says "Error" instead, you'll have to remove the file before being able to transition staging to live. Sources can be removed by clicking on the "x" button in the top left. Sources are looped by default, and loop can be toggled by clicking on the circular arrow button next to the "x". Volume for each source can be adjusted with the slider.

### A Note About Memory

Right now, this application requires a large amount of working memory (~2 GB for reasonable length audio files). The reason for this is that the uncompressed audio is held entirely in-memory. This is currently a limitation of the audio engine being used, and may be fixed at some point in the future. But for now, unless you have upwards of 16GB, I would not recommend importing hours long sources into this application.

## The center controls

Sources are moved between staging and live by using the center controls. You can quickly move sources, use a default 5 second fade, set your own fade time, or copy the live sources back to staging. Each of these function can also swap the sources instead of overwriting live with staging (Default). This option is controlled by the toggle at the bottom of the control set.

## Saving Cues

Cues can be created from either of the live or staged sources by using the "New Cue" button at the bottom of the corresponding section. The current sources, volumes, and loop statuses of the sources will be saved and stored in a cue. You can set the category and name of a cue to whatever you want (duplicates are ok). Cues are also able to save an optional fade time which will be loaded in to the center controls when you stage the cue.

To stage a cue, just click on the blue arrow next to the cue name. Staging a cue will replace all of the current sources in staging. Clicking on the name of a cue will bring up additional options that let you update the definition of a cue, the name of a cue, or will let you delete a cue.

### Pre-loading cues

Cues can pre-load their sources, assuming you have enough memory to do so. Pre-loaded sources do not need to read files again from disk, so the pause that happens when files are loaded from disk no longer occurs. Be careful about using this feature, as the application has no problem using up all of the available memory that it can. Cues can be unstaged when they're no longer needed.

### Exporting and Importing Cues

Cues can be exported to a JSON file with the corresponding menu option (accessible under Cues > Export). The cue file saves sources by file location, so if you're using local files, you can't really share your cues. If you're using YouTube sources, any user will be able to read and use the cues that you have prepared.

Cues can be imported in two ways: append or replace. Replace deletes all of your current cues and replaces them with the imported ones. Append adds the imported ones to your current cues.