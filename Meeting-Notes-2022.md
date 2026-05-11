## September 11th, 2022 at 8:00 PM EST

Attendees: Banks, BDaroz, Chris Gerth, Jeremiah, JN25, Mohammad, Tyler (WPILib)

* Address camera exposure questions
    * So far most settings have been optimized for retroreflective, no longer the case
    * Proposal: create a "retroreflective" or "normal" setting in the UI, tweak parameters based on this
    * Retrorefletive = today. Normal = nearly defaults - let "auto everything" make the best human-visible picture possible. Use Normal for Aurco and Driver mode pipelines
* Libcamera for 2023?
   * Is GPU accel necessary for the 2023 season / would people care
   * 
* Turning back on AWB in order to detect AprilTags better

* 3D Visualization bug 
   * HTML Canvas bug 
   * Clean up 3D display code with Javascript (find someone who wants to do this) to make it stop going off of the screen

* SolvePNP is non deterministic
    * When faces straight on the target, you get twitching on the estimated pose of the target 
    * alternative solver? AprilTag has a built in pose estimator that we could look into 
    * Looking at different papers for implementations
    * https://ieeexplore.ieee.org/abstract/document/862199?casa_token=PeAdivlPlkUAAAAA:5y13hzNTk4x2eNg_Fiml0PkIiSIWUzgedDhhepUucLGgGNmLGY_DkX98oH98PPmPDljQvhZ64cw
    * Matt said he can write JNI if he ahs for the AprilTag pose estimation to play around
* Parallel path and prioritize non GPU accel for LibCamera
* April Tag Pose API
   * Need to flesh out the API from the camera detecting a certain tag to get your current Pose on the field 
   * Working on it and make sure that kids learn something (not a blackbox that just returns robot pose)
   * Need to figure out pose flipping (don't know if FIRST will have all unique things on the field or just duplicates)
   * Either way can figure it out
   * Chris said he can work on the JS side of the webview, Matt can do the JNI, Mohammad will do PhotonLib API
* NetworkTables bug
   * No one has been able to reproduce anything, wait for network and boot and recommend static IP everywhere