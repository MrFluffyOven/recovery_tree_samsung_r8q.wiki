**Testers are Welcome to Edit Their GSI testing Results in.**

If your screen is suspiciously dim, setup your phone, wait for the PHH menu to appear and turn any misc setting on and back off, then turn your brightness on full

**Main Treble Settings required:**

Misc: Use System Wide BT HAL

Samsung Features: Enable access to all cameras

If calls arent working use samsung audio Policy

5G Model has all the same bugs, but I'm hearing there is some trouble getting Mobile network connected on the 5G Model

voLTE will not work on the phones I'm hearing due to Samsungs implementation of the features

S20 FE uses a vendor image of VNDK 30.0 which is Android 11, this means any GSI below android 11 will not work, do not attempt to flash an android 10 or below GSI

**People have contacted me asking about GSI's that aren't on this list, take a note that I've been updating PHH's GSI list and adding GSI's too it, I check the list daily for updates, as well as looking on maintainers GitHubs and Download pages, if it's not on this list, it doesn't boot on the S20FE Snap.**

**Very Important Shout-out to TurboUI which although it's not a GSI, it's an amazing System to use More about that on [XDA](https://forum.xda-developers.com/t/turboui-rom-for-samsung-galaxy-s20fe.4561863/)/[Telegram](https://t.me/projectxs20fe)**

[Telegram S20FE Modding Group](https://t.me/s20femodding/1)

Update: July 17: Only Working GSIS Listed.

Update: July 24: When stable Android 14 GSIs Start to release Android 12 will be removed from this Chart.

Update: July 26: From Aug MrFlufyOven will include both Vanilla Links and Gapps links.

Update: July 30: TheAttila's Rising OS won't set up Google play on setup, skip this step, wait till the device is loaded, pull down the quick settings bar, if it's not working reboot your device and it should be working!.

Update: Aug 3: Ahnet, and TheAttila have announced they currently will not be doing any more GSIs, and Linux4 Is not planning to update LeafOS until Android 14 is out, I will keep this chart updated, but releases may be slow this month. July GSIs with (*) will be tested in Aug if updated.

Update: Aug 12: Download links not working are being repaired!

|**Telegram Links**|	
|:-:|
|[Phhusson AOSP](https://t.me/phhtreble)|
|[LeaOS](https://t.me/leaos_group)|
|[Spark/Arrow/Ancient/crDroid](https://t.me/naz_dev)|
|[TheAttila GSIs](https://t.me/the_gsis)|
|[PixelExperiencePlus/EvolutionX](https://t.me/poncesgsi)|
|[YAAP](https://t.me/ahnetgsi)|
|[BiancaProject](https://t.me/shirayuki_plygrnd)|
|[LeafOS](https://t.me/leaf's)|
|[LeOS](https://t.me/LeOS_Support)|
|[ProjectElixir](https://t.me/universalgsi)|


**Android GSIs**

**Sep 2023**

|**GSI NAME**|
|:-:|
|**Bluetooth**|
|**Fingerprint**|
|**Gapps**|
|**TrebleMenu**|
|**SELinux**|
|**Speakerphone**|
|**Security**|
|**BlackTheme**|
|**AOD**|
|**Maintainer**|
|**Android**|
|**Release Day**|
|**Download**|
|**Vanilla Download**|
|**MFO Test?**|


**Aug 2023**

|**GSI NAME**|ArrowOS|Project Blaze|YAAP(*)|EvolutionOS|PixelOS|Pixel Experience +(*)|crDroid|LineageOS TD(*)|LineageOS Light|DerpFest(*)|ProjectElixir(*)|YAAP|A13|LeOS 19.1|A12|	
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|**Bluetooth**||X|-|Working|Working|-|Working|Working|X|Working|Working|Working|X|-|X|
|**Fingerprint**|Working|X|-|Working|X|-|Working|Working|X|Working|Working|Working|X|-|X|
|**Gapps**|Working|X|-|Working|Working|-|Working|Working|Cert Error|Working|Working|Working|X|X|X|
|**TrebleMenu**|Available|Available|Available|Available|Available|Available|Available|Available|Available|Available|Available|Available|Unavailable|Available|Unavailable|
|**SELinux**|X|X|-|Enforcing|X|-|X|X|X|Enforcing|Enforcing|X|X|X|X|
|**Speakerphone**|Working|X|-|Working|Working|-|Working|Working|Working|Working|Working|Working|Working|-|Working|
|**Security**|Aug 2023|X|Aug 2023|July 2023|Aug 2023|Aug 2023|Aug 2023|Aug 2023|Aug 2023|Aug 2023|July 2023|July 2023|Aug 2023|July 2023|Aug 2023|
|**PureBlack Theme**|Yes|X|-|Yes|Yes|-|Yes|Yes|Yes|Yes|Yes|Yes|X|-|X|
|**voLTE**|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|
|**AOD**|Yes|X|-|Yes|Yes|-|Yes|X|X|Yes|Yes|Yes|-|-|-|
|**Maintainer**|Nazim|j7b3y|Ahnet|Ponces|MisterZtr|Ponces|Nazim|AndyYan|AndyYan|KoysX|Lynix&KrutosX|Ahnet|Google|Harvey186|Google|
|**Android**|13.1|13.1|13.1|13.1|13.1|13.1|13.1|13.1|13.1|13.1|13.1|13.1|13.1|12.1|12.1|
|**Release Day**|31st|24th|24th|22nd|21st|21st|19th|15th|13th|9th|6th|6th|2nd|1st|1st|
|**Download**|[Link](https://github.com/naz664/ArrowOS_gsi/releases/download/v2023.08.31/ArrowOS-13.1-arm64_bgN-Unofficial.img.xz)|X|[Link](https://github.com/ahnet-69/treble_yaap/releases/download/20230824/YAAP-UNOFFICIAL-20230824-arm64-bgN.img.xz)|[Link](https://github.com/ponces/treble_build_evo/releases/download/v2023.08.23/evolution_arm64-ab-7.9.7-unofficial-20230823.img.xz)|[Link](https://github.com/ponces/treble_build_pe/releases/download/v2023.08.21-plus/PixelExperience_Plus_arm64-ab-13.0-20230821-UNOFFICIAL.img.xz)|[Link](https://sourceforge.net/projects/misterztr-gsi/files/PixelOS/Android%2013/PixelOS-13.0-20230821-arm64_bN.img.xz/download)|[Link](https://github.com/naz664/crDroid_gsi/releases/download/v2023.08.19/crDroid-9.8-arm64_bgN-Unofficial.img.xz)|[Link](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/lineage-20.0-20230815-UNOFFICIAL-arm64_bgN.img.xz/download)|[Link](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-light/lineage-20.0-20230813-UNOFFICIAL-gsi_arm64_gN.img.xz/download)|[Link](https://github.com/KoysX/treble_DerpFest_GSI/releases/download/2023.08.10/DerpFest-13-Community-Tango-arm64_bvN-gsi-20230810-0823-Gapps.img.xz)|[Link](https://www.pling.com/p/1960767/)|[Link](https://github.com/ahnet-69/treble_yaap/releases/download/20230806/YAAP-UNOFFICIAL-20230806-arm64-bgN.img.xz)|X|X|X|
|**Vanilla Download**|[Link](https://github.com/naz664/ArrowOS_gsi/releases/download/v2023.08.31/ArrowOS-13.1-arm64_bvN-Unofficial.img.xz)|X|[Link](https://github.com/ahnet-69/treble_yaap/releases/download/20230824/YAAP-UNOFFICIAL-20230824-arm64-bvN.img.xz)|X|X|X|[Link](https://github.com/naz664/crDroid_gsi/releases/download/v2023.08.19/crDroid-9.8-arm64_bvN-Unofficial.img.xz)|[Link](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/lineage-20.0-20230815-UNOFFICIAL-arm64_bvN.img.xz/download)|[Link](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-light/lineage-20.0-20230813-UNOFFICIAL-gsi_arm64_vN.img.xz/download)|X|X|[Link](https://github.com/ahnet-69/treble_yaap/releases/download/20230806/YAAP-UNOFFICIAL-20230806-arm64-bvN.img.xz)|[Link](https://ci.android.com/builds/branches/aosp-android13-gsi/grid?)|[Link](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp)|[Link](https://ci.android.com/builds/branches/aosp-android12-gsi/grid?)|
|**MrFluffyOven Testing?**|Yes|Yes|Next Test Sep|Yes|Yes|No, View July|Yes|Yes|Yes|Yes|Yes|Yes|No, but Obvious|No, July is stable|No, but Obvious|



**July 2023**

|**GSI NAME**|RisingOS|PixelExtended|ProjectBlaze|HavocOS|LeOS 19.1|crDroid(*)|EvolutionX(*)|MikuUI|LeafOS|LeOS20|Pixel Experience Plus|A14 B4|PixelOS(*)|LeaOS(LOS20)|AOSP|ArrowOS(*)|**GSI NAME**|		
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|**Bluetooth**|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|X|Working|Working|Working|X|**Bluetooth**|
|**Fingerprint**|Working|Working|Working|Working|Working|Working|Working|Working|X|Working|Working|X|X|Working|Working|Working|**Fingerprint**|
|**Gapps**|Working|Working|Working|Working|X|Working|Working|Working|Certification Error|Incompatible|Working|Working|Working|Working|Not Included|Working|**Gapps**|
|**TrebleMenu**|Available|Available|Available|Available|Available|Available|Available|Available|Available|Available|Available|X|Available|Available|Available|Availible|**TrebleMenu**|
|**SELinux**|X|X|Enforcing|X|X|X|Enforcing|Enforcing|X|X|X|X|X|X|X|X|**SELinux**|
|**Speakerphone**|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|Working|**Speakerphone**|
|**Security**|July 2023|July 2023|July 2023|July 2023|July 2023|July 2023|July 2023|July 2023|July 2023|July 2023|July 2023|June 2023|July 2023|July 2023|July 2023|June 2023|**Security**|
|**PureBlack Theme**|Yes|Yes|Yes|Yes|X|Yes|Yes|X|X|X|X|X|Yes|Yes|Yes|Yes|**PureBlack Theme**|
|**voLTE**|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|**voLTE**|
|**AOD**|Yes|-|Yes|Yes|-|-|Yes|-|-|-|Yes|-|-|-|-|-|**AOD**|
|**Maintainer**|TheAttila|TheAttila|TheAttila|TheAttila|Harvey186|Nazim|Ponces|xiaoleGun|Linux4|Harvey186|Ponces|Google|MisterZtr|Iceows|Phhusson|Nazim|**Maintainer**|
|**Android**|13.1|13.1|13.1|13.1|12.1|13.1|13.1|13.1|13.1|13.1|13.1|14|13.1|13.1|13.1|13.1|**Android**|
|**Release Day**|29th|28th|26th|25th|23rd|23rd|18th|17th|17th|15th|13th|10th|10th|9th|6th|6th|**Release Day**|
|**Download**|[Link](https://sourceforge.net/projects/thegsis/files/risingOS/risingOS-v1.2.5-Camelot-arm64_bgN-core-UNOFFICIAL.img.xz/download)|[Link](https://sourceforge.net/projects/thegsis/files/PixelExtended/28072023/PixelExtended-5.9-arm64_bgN-UNOFFICIAL.img.xz/download)|[Link](https://sourceforge.net/projects/thegsis/files/ProjectBlaze/ProjectBlaze-v2.8-arm64_bgN-UNOFFICIAL.img.xz/download)|[Link](https://sourceforge.net/projects/thegsis/files/HavocOS/Havoc-OS-v6.0-arm64_bgN-UNOFFICIAL.img.xz/download)|[Link](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp)|[Link](https://github.com/naz664/crDroid_gsi/releases/download/v2023.07.23/crDroid-9.7-arm64_bgN-Unofficial.img.xz)|[Link](https://github.com/ponces/treble_build_evo/releases/download/v2023.07.18/evolution_arm64-ab-7.9.5-unofficial-20230718.img.xz)|[Link](https://github.com/xiaoleGun/treble_build_miku/releases/download/TDA-0.18.0/MikuUI-TDA-0.18.0-arm64-ab-gapps-20230717-UNOFFICIAL.zip)|[Link](https://dl.leafos.org/beta/leaf_gsi_arm64/20230717_0353/)|[Link](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp)|[Link](https://github.com/ponces/treble_build_pe/releases/download/v2023.07.13-plus/PixelExperience_Plus_arm64-ab-13.0-20230713-UNOFFICIAL.img.xz)|[Link](https://dl.google.com/developers/android/udc/images/gsi/gsi_gms_arm64-exp-UPB4.230623.005-10442412-4bb79c22.zip)|[Link](https://sourceforge.net/projects/misterztr-gsi/files/PixelOS/Android%2013/PixelOS-13.0-20230710-arm64_bgN.img.xz/download)|[Link](https://sourceforge.net/projects/altairfr-huawei/files/LeaOS-20.0/LeaOS-20.0-20230710-arm64_bgN.img.xz/download)|[Link](https://github.com/TrebleDroid/treble_experimentations/releases/download/ci-20230706/system-td-arm64-ab-vanilla.img.xz)|[Link](https://github.com/naz664/ArrowOS_gsi/releases)|**Download**|


**Other**
|**GSI NAME**|BiancaProject|LeaOS:AOSP|AncientOS|SparkOS|		
|:-:|:-:|:-:|:-:|:-:|
|**Bluetooth**|X|Working|Working|Working|
|**Fingerprint**|Working|X|-|-|
|**Gapps**|X|Working|Working|Working|
|**TrebleMenu**|Available|Available|Available|Available|
|**SELinux**|Enforcing|X|Enforcing|X|
|**Speakerphone**|Working|Working|Working|Working|
|**Security**|June 2023|June 2023|March 2023|Feb 2023|
|**PureBlack Theme**|Yes|Yes|Yes|Yes|
|**voLTE**|X|X|X|X
|**Developer**|ItzKaguya|Iceows|Nazim|Nazim|
|**Android**|13|13|13|13|
|**Release Day**|21st(June)|16th(June)|25th(Mar)|20th(Mar)|
|**Download**|[Link](https://sourceforge.net/projects/itzkaguya-gsi/files/BiancaProject/)|[Link](https://sourceforge.net/projects/altairfr-huawei/files/TrebleDroid-GSI/)|[Link](https://www.pling.com/p/1766574/)|[Link](https://github.com/naz664/SparkOS_gsi/releases)|



<br>
<details>
<summary>Discontinued GSIs</summary>
<br>

**Android 12 & 13 (Discontinued)**


**Jan - June 2023**
|**GSI NAME**|BananaDroid|PixelOS|Xtended|Derpfest|LMODroid|VoltageOS|ProjectBlaze|FluidOS|RiceDroid|	
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|**Bluetooth**|Working|-|Working|X|-|-|Working|Working|Working|
|**Fingerprint**|Working|-|Working|
|**Gapps**|Working|Working|Working|Working|X|-|Working|Working|Working|
|**TrebleMenu**|Available|Available|Available|Available|Available|Available|Available|Available|Available|
|**SELinux**|Enforcing|-|Enforcing|Enforcing|-|-|X|Enforcing|X|
|**Speakerphone**|Working|Working|Working|Working|Working|Working|Working|Working|Working|
|**Security**|May 2023|May 2023|May 2023|May 2023|May 2023|Feb 2023|Feb 2023|Feb 2023|Jan 2023|
|**PureBlack Theme**|Yes|Yes|Yes|Yes|X|-|Yes|Yes|Yes|
|**voLTE**|X|X|X|X|X|X|X|X|X|
|**Developer**|TheAttila|TheAttila|TheAttila|TheAttila|Lynix|Soli|j7b3y|TheAttila|Lynix|
|**Android**|13|13|13|13|13|13|13|12.1|13|
|**Release Day**|27th May|24th May|21st May|17th May|13th May|17th Mar|24th Feb|24th Feb|20th Jan|
|**Download**|[Link](https://sourceforge.net/projects/thegsis/files/BananaDroid/27052023/BananaDroid-Tanduk-arm64_bgN-UNOFFICIAL.img.xz/)|[Link](https://sourceforge.net/projects/thegsis/files/PixelOS/24052023/PixelOS-13-arm64_bgN-UNOFFICIAL.img.xz/download)|[Link](https://sourceforge.net/projects/thegsis/files/Xtended/21052023/Xtended-XT-v7.0-arm64_bgN-UNOFFICIAL.img.xz/download)|[Link](https://sourceforge.net/projects/thegsis/files/DerpFest/17052023/DerpFest-13-Tango-arm64_bgN-UNOFFICIAL.img.xz/download)|[Link](https://github.com/ItsLynix/pineapple1/releases/tag/LMOdroid)|[Link](https://github.com/Soli666/VoltageOS-GSI/releases)|[Link](https://sourceforge.net/projects/thegsis/files/FluidOS/FluidOS-arm64_bgN-UNOFFICIAL.img.xz/download)|[Link](https://sourceforge.net/projects/any-artifact/files/GSI/ProjectBlaze/v2.5_230224/)|[Link](https://github.com/ChonDoit/treble_cherishos_patches/releases)|