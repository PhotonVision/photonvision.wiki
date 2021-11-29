# November 23rd, 2021 at 7:00 PM EST

Attendees: Matt, Gerthworm, Banks, Mohammad, Jason



* PhotonVision CD Post
    * Kickoff release things / updates about what’s new
        * Mid december
        * Colored Shape and Pose2D stuff
    * Bump dev post?
* Versioning Issue on 2021.1.8 (fixed)
    * Name of the release .jar is wrong
    * UI shows 2021.1.7 when running 2021.1.8 on PC
    * CI Broken on macos 
* [2022 Season Goals](https://github.com/PhotonVision/photonvision/milestone/1)
    * 3D Model for 2022 goal soon after kickoff
        *  Similar to how we have a 2020 goal
    * Writing a 2022 game example code for whatever it requires (if its different enough from what we have already)
    * Getting testing / more user feedback
    * Relicensing
        * Most things in the code base can be relicensed sans the UI
* Gen. PhotonVision
    * [Add support for uploading new .jar](https://github.com/Chameleon-Vision/chameleon-vision/blob/master/chameleon-server/src/main/java/com/chameleonvision/web/RequestHandler.java#L226)
    * Add persistent gain settings
    * Dependabot PRs
        * WPI Format failing still
    * Server Mode / NT Things
        * Merge connected notification icon PR (Matt)
        * Make it more clear in documentation what Server Mode is and how all network tables things should work (mohammad)
* Romi (Mohammad)
    * Can test before kickoff on romi hardware 
    * Note FS must be set R/W before installing
    * Note FS must be set R/W for settings changes to persist
    * Notes about logging, settings, etc. needing to be in RW for those to save
* Documentation
    * Document colored shape pipelines (Jason?)
    * Finish and merge panels PR (Mohammad)
    * Document vendor pins and overall things like that (would need to be someone who knows all this stuff)
* Branding
    * Update colors (lighter shade of black is used in reality)
* Post Season Goals
    * AruCo Tag Support
    * Champs vision talk?


# August 25th, 2021 at 9:00 PM EDT

Attendees: Matt, Mohammad, Krish, Banks, Declan, Gerthworm, Jason



* Goals for 2021-22 Season
    * Idea: Get a full season of testing in for PhotonVision along with a full release
    * Collecting feedback from teams?
* Release Schedule
    * Maybe aim for beta in the next month, full release by November/december, and bugfix releases as necessary during the season?
* Support “Commitments”
    * Commit to review any new PRs and new dev onboarding
    * Features
        * Not committing to any major feature changes/additions?
        * ColoredShapePipeline?
    * Bug Fixes/Development
        * Picam white balance / green tint issue
            * [Give gain slider more flexibility · Issue #272 · PhotonVision/photonvision (github.com)](https://github.com/PhotonVision/photonvision/issues/272)
            * Set Red and White Balance to better defaults
        * Add new 3D models for relevant 2021-22 field thing(s) when possible
            * Add PDF for image calibration document instead of png
        * Fix Romi issues
            * [PhotonVision not Working on Romi Robot · Issue #274 · PhotonVision/photonvision (github.com)](https://github.com/PhotonVision/photonvision/issues/274)
            * Fix FileLogger throwing and dying on R/O FS
            * Change in docs
                * Note FS must be set R/W before installing
                * Note FS must be set R/W for settings changes to persist
                * Notes about logging, settings, etc. needing to be in RW for those to save
        * [Pipeline set to first of list on startup rather than last selected · Issue #271 · PhotonVision/photonvision (github.com)](https://github.com/PhotonVision/photonvision/issues/271)
    * Documentation
        * Willing to still update and maintain documentation as needed, review PRs, etc
        * Two open PRs needing review
            * [Added Pose2D documentation by mdurrani808 · Pull Request #107](https://github.com/PhotonVision/photonvision-docs/pull/107)
            * [Added networking and port forwarding by mdurrani808 · Pull Request #104](https://github.com/PhotonVision/photonvision-docs/pull/104)
        * [Add documentation for Shape detection, Camera Calibration, Solve PNP and Hardware/Metrics. · Issue #10 ](https://github.com/PhotonVision/photonvision-docs/issues/10)
            * Still relevant to scope?
* Currently open issues:
    * 
