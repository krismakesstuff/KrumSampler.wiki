## Features Reference List

This is a list of all of the features in KrumSampler and how to use them. It's here for reference. 

### Info Panel
- This responds to your mouse's position and gives a brief decscription of what you are hovering over.
  - This is located at the bottom of the UI and can be toggled by clicking the white "i" icon in the bottom left corner of the plug-in.  
 
### File Browser (1.5.0-Beta)
 - The left side of the plug-in is dedicated to file management. There are three sections, The File Browser, Favorites, and Recent sections. Each section header can be double-clicked to either maximize of minimize them. You can also drag them up or down to resize. 
	- You can right click the Favorite and Recent Sections to clear them.
	- Right click files to get a set of actions. 
	- All audio files under 20 seconds long can be auditioned by double-clicking. If auto-play is on, it will audition with every click. 
	- You can click the Hide browser button on the top left of the browser and it will collapse the whole section.
	- The File Browser section lets you browse the files on your computer and any external hard drives. 
		- The arrow on the left of the File Browser will take your browser "up" a folder. 
		- The address bar shows your currently viewed location and can also be clicked on. Once clicked, a drop down list will appear and show your external drives, common places (Desktop, Documents, etc.), and user saved places. You can save a "Place" by right clicking a folder and selecting "add to Places". You can additionally delete them by right clicking them in the address bar drop down list. 
		- Add samples to the Favorites section, by right clicking and selecting "add to Favorites", you can also drag and drop them on the Favorites section. 
	- The Recent section is where the samples that have been made into modules get remembered. These will automatically populate as you assign samples.

### Drop Sample Area (1.5.0-Beta)
- Drag and drop samples onto the Drop Sample Area.
  - A new channel strip module will be created and immediatley be listening for a midi message and will start out with the default grey color.
  - You can also drop multiple samples and it will create modules for every sample. They will all automatically be listening for the same midi message. This is great if you are combining multiple samples for one sound, but that might not always be the desired workflow. In the future this will be a global preference to toggle this behavior.
  
### Module Features
All of the features that comprise a channel strip module.

1. #### Volume, Pan & Clip Gain
    - All sliders can be reset to default values when you double click on them or an alt+click.
    - The clip gain slider will appear when your mouse is over the thumbnail. You can click and drag the slider or just scroll with the mouse over the thumbnail to adjust the clip gain.
2. #### Pitch (1.4.0-beta)
    - Click and drag the Pitch button up or down to change the pitch in semi-tones. 
    - Double-click to reset to original pitch.
3. #### Reverse (1.4.0-beta)
    - Toggles which direction the sample is played. 
1. #### Play Button
    - Clicking this plays the currently assigned sample. 
4. #### Mute (1.4.0-beta)
    - Mutes the sample from playing. This also decreases the amount of voices being used to render the audio.
5. #### Thumbnail 
    - This is the waveform of your sample
    - You can  "hot swap" samples by dragging a sample from the Favorites section and dropping it on the thumbnail of the desired module.
    - This makes it SUPER easy to try different samples with an already programmed beat. This is safe to do while playing, so loop your beat in your DAW and swap out the samples as you see fit. 
    - In order to hot swap the file has to be from the Favorites section, for now the hot swapping doesn't support external drag and drops.
6. #### Time Handles (1.3.0-beta)
    - These handles choose which part of the sample to play when triggered. You can drag the handles underneath the thumbnail to set the start and end positions. The waveform will reflect the part of the sample that will be played.
7. #### Menu Button 
    - Clicking this will open up the Settings Overlay, here you can change the color of the module or delete the module. To close the menu click on the menu button again or the x button in the overlay.
8. #### Title Box
    - You can rename the module by double clicking on the name at the top. 
9. #### Aux Outputs (1.3.0-beta)
    - each module has it's own output. By default, everything goes out 1-2. But you have the ability to bus out your modules in groups or however you see fit.
    -  You have to set up channels in your DAW to recieve these outputs. If you don't know how to do that, I show it in my walkthrough video. It's very easy, and let's you put your own plug-ins on seperate outputs of the sampler. 
    - You have to use them in consecutive order. Meaning, you can't have modules outputting to Output 5-6, without first having a module use Output 3-4.
    - For AU: you'll have to use the Multi-Output version when instantiating your plugin. In Logic, you then have to go to the mix window and create Aux channels. 
10. #### Drag Handle (1.5.0-Beta)
    - Clicking selects the module
    - Clicking and dragging left to right rearranges the module's position
### Hide Browser Button
- This makes the window smaller by hiding the File Browser section. This gives you some more screen real estate to program your midi and interact with your DAW. 
  - Click the arrow button on the upper left side of the plug-in to accomplish this. 
### Multi-Control (1.5.0-Beta)
- Select multiple modules using shift or control key modifiers.
    - Shift modifier will select all modules in-between 2 modules.
    - Control modifier will select the new module, while retaining the previous selection.
- With multiple modules selected, holding down shift will activate Multi-Control, signified by a red outline around all the channel strips that are being Multi-controlled.
    - While holding down shift, you can change parameters on one module and it will be change the same parameters on all the other selected modules.
    - This also works with the Play button. Select any modules and audition them together.

## Notes
- There are some intentional limitations. I want to limit the cpu usage and make sure to leave plenty of compute for other plugins. I feel as though the limitations should be high enough not to interfere with most use-cases, but it may not be and I'm open to raising these. This may or may not be the best way to do this, idk!
  - The maximum file length a sample can be is 20 seconds. 
  -  The maximum number of channel strips modules is 20. 
  -  The maximum number of voices that the sampler has is 40. This just means it can render 40 files at the same time (technically it's 41, but one voice is always preserved for the file previewing function). 
- I envision only one instance of the plugin running per session and housing all your samples for easy mixing and file management. 
  - That being said, there's nothing stopping you from having multiple instances running (Although, I haven't tested this scenario much)
- Currently only the VST3 and AU builds are available
  - This plug-in comes in AU and VST3 formats, and will run on Windows and MacOS. (AAX coming soon!!)
  