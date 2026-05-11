## June 2, 2024

Happy post-champs!

* V4l sucks
  * V4l property set every time you drag the exposure slider slow, leads to delay and sometimes camera drivers can freak out
  * UI -- need to debounce somehow
* Double-rounding and cscore + photon quirk handling also sucks
  * Drive switch to raw units on v4l properties in whole web UI plz
* Arducam cameras all having same USB VID + PID -- quirk system needs reworking
  * Pop-up to select instead of hidden on cameras tab? Something more visible (see [1300](https://github.com/PhotonVision/photonvision/issues/1300))
* Camera calibration UX
  * Large JSON files are hard to work with
  * Not clear that you can click on a resolution in the table to get more info?
  * Better metric for how many photos to capture instead of just a number? Do we even need a number, since people may just take exactly 15 and call it a day. Completeness instead of count?
* Settings import/export
  * Split between camera calibrations, all the different kinds of settings files. Not super obvious how that works?
  * Document process for setting up hot spare devices?
* Stream resolution probably shouldn't default to max resolution these days -- open up current CSI camera only logic
  * Do we also wanna expose quality in the UI?
* Be louder about the bandwidth limit and how to work around it
* [Gstreamer camera streaming](https://github.com/PhotonVision/photonvision/issues/954) should be a thing please
* (nit) the log viewer being fixed line height leads to some rendering silliness -- is there a new Vue component we can use instead?
* Camera matching continues to suck and the impact when it doesn't work
  * Matching as a "new" camera is currently GG your settings are gone
  * Confusing why renaming a camera in the web UI != renaming the camera in arducam != camera's name
  * Importing/exporting the whole set of camera settings at once would help with recovery (we currently don't allow this, only all settings (network, camera, etc))
  * Method to change binding of physical camera <--> camera configuration
  * Can we get our hands on the arducam protocol to change USB parameters? 
  * Maybe use serial number only if we can
  * Avoid accidentally creating new camera configurations wherever possible
  * Proposal: never create new camera configurations without user input, popup to take action (is this a new camera, or an existing camera that i need to copy configuration from?)
  * Can we also warn if cameras are identical by everything except for USB port? That's the one thing we can't detect right now. 