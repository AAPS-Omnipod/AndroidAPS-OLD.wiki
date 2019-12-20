# Omnipod Eros testing

**IMPORTANT: Please don't use Omnipod code for treating your diabetes yet. At the moment code is totally experimental and should be used only for testing (and NOT running on living person (or animal)).**

## Info about project
I have stolen this page from previous RileyLink project, but this might stop some repeating questions.

### Where are the binaries?
AAPS (Android APS) is Do-It-Yourself project, which means you have to build binaries yourself.

### Can I use AAPS Omnipod plugin on live person?
NO. We are still in development, which makes this plugin unreliable. 

### When will be Omnipod plugin released?
Not very soon. 
If you want more detailed info on open tickets, please follow us in gitter room or you can see what we still have left over in Project overview (https://github.com/AAPS-Omnipod/AndroidAPS/projects/1 and https://github.com/AAPS-Omnipod/AndroidAPS/projects/2)

### Where is "our" gitter room
Like I said most of communication happens in our gitter room which can be reached on following link: https://gitter.im/AAPS-Omnipod/community

### How to configure Pump and RileyLink to start
If you continue on this page, there should be all instructions needed. 

### More QA
If you think I forgot any of QA, please send me the mail and I will update it.

## Requirement for testing
- RileyLink device with correct firmware (minimal 2.2 (for 433 Mhz) - This is default shipped firmware (if you bought RL now), so it should work Out-Of-The-Box
- Compatible Pods:
    - Eros


## How to prepare software
- Disable Auto-rotate on your phone
- In AAPS go to Maintenance and select Log settings, disable option "Autosense" (this options produces a lot of entries, which creates big log files, and data there is not important for Omnipod testing)
- **Enable engineering mode on AAPS (This will make Omnipod option visible in Pumps)** Here are [instructions](https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Update-to-new-version.html?highlight=engineering%20mode).
- If you are new tester with Omnipod, please download latest "release". After you have tested for a while, you can upgrade to my development branch, but be prepared that not everything will work.
- **Do not pair RileyLink with your Phone**. If you paired your RL, then AAPS won't be able to find it in configuration.
- It might happen that Wizard won't work for you. If this is the case select Virtual Pump and finish the wizard, and when you are out of wizard, go to Config Builder, select Omnipod and configure.


## History of Test releases (and main branch)
None so far. First release will come in January of 2020.