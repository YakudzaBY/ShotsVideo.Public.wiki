ShotVideo automating video creation related to shooting sports, such an IPSC, IDPA etc.
It's a Windows Desktop application automating Video creation supporting
1. [Davinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve)
1. [CapCut](https://www.capcut.com/my-edit?from_page=landing_page&start_tab=video) desktop version

It helps to create videos of different kinds:
1. [Single stage](https://www.youtube.com/shorts/6uvlp9JSs0c) (using Davinci, might be obsolete in CapCut)
1. [Single stage comparison](https://www.youtube.com/shorts/8RhOVv28g_M) (using CapCut, migrating to Davinci)
1. [Whole Event for single shooter](https://www.youtube.com/watch?v=3g3UijN1ZB0&t=4s) (100% in CapCut, 70% in Davinci)

# Usage
1. Create a folder on your PC for an Event/Competition.
1. Create a Results file.
1. Create a subfolder per camera (for example IGO and Phone) and copy files from relevant cameras into it. Please check [[Recognition-tips]] to improve recognition success rate.
1. Run Squad.py choosing Event folder. It would attempt to bind video to Score from Results. I.e. to recognize Shooter+Division+Stage.
1. Run script/comand relevant to the video type you would like to generate.
