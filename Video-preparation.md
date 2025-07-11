# Prepared
Prepared videos have following files structure
* **Event** _(any name you like)_
  * Results.url
  * **Shooter 1** _(for example "Yakutik Vitaly")_
    * **Division 1** _(abbreviation, for example "PCCO")_
      * **Camera** _(for example "IGO")_
        * 01.mp4 _(file name corresponds to stage Number)_
        * 02.mp4
        * ...
        * 11.mp4
      * **Camera 2**
        * 02.mp4
        * ....
        * 12.mp4
    * **Divison 2** _(for example PO)_
      * ...
  * **Shooter 2**

You can do this manually, or run automatic preparation tool as described below.

# Preparation
1. Create a folder on your PC for an Event/Competition.
1. Create a [[Results file|Results file creation]].
1. Create entity folder(s) with hint for recognition:
   1. If all videos belong to one shooter - name it "LastName FirstName" (i.e. Yakutik Vitaly)
   1. If you captured multiple shooters in same squad - name "Squad Number" (i.e. 32)
1. Inside entity folder(s) Create a subfolder per camera (for example IGO and Phone) and copy files from relevant cameras into it. Please check [[Recognition-tips]] to improve recognition success rate. So that your folder structure would look like following:
   * **Event** _(any name you like)_
      * Results.url
      * **Shooter** _(for example "Yakutik Vitaly")_
         * **IGO**
            * vid_123.mp4
            * abc.mp4
            * ...
         * **Phone**
            * ...
      * **Squad** _(for example "32")_
         * **Phone**
            * 456_789.mp4
            * aqwe.mp4
            * ...
1. Run [Utility\Prepare.py](https://github.com/YakudzaBY/DavinciScripts/blob/main/Utility/Prepare.py) choosing Event folder. It would attempt to bind video to Score from Results. I.e. to recognize Shooter+Division+Stage.
Some of the videos might not be automatically recognized and would require manual preparation.