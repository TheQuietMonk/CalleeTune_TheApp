# CalleeTune
Welcome to the official, and the only legitimate, source of information for **CalleeTune**, the app.

This document serves as the public face of the app, providing a user guide and a dedicated space for feedback. 

## License
This software is provided as freeware. You are free to redistribute the exact binary file for free, but charging money for it — either standalone or as part of a larger electronic or physical package—is strictly prohibited. See the [LICENSE](LICENSE) file for full details.

## Table of Contents
1. [Introduction](#introduction)
2. [Downloads](#downloads)
3. [System Requirements](#system-requirements)
4. [App Demo](#app-demo)
5. [User Interface (UI) Guide](#user-interface-ui-guide)
6. [Permissions Explained](#permissions-explained)
7. [Bug Reports & Feature Requests](#bug-reports--feature-requests)

---

## Introduction

**CalleeTune** is a utility application envisioned and created to enhance your Android device's incoming call experience. It is the first-of-its-kind application that allows resumable ringtone playback. Neither Android nor iOS native ringers offer a ringtone experience like CalleeTune. However, CalleeTune is available only for Android platform.

**The Purpose:** It is lovingly created in response to a single question: _what if my favourite music/song set as a ringtone could continue across calls rather than start from the beginning on every incoming call so that I could hear it the whole?_ That'it. **CalleTune** allows the ringtone playback to resume from the last stopped position across incoming calls, allowing you to hear the whole song, divided in parts, across calls. Additionally, it provides you with an option to set your favourite music/song as a system ringtone from within it. 

**Privacy First:** CalleeTune requires specific system access to serve its purpose reliably, but it **DOES NOT** collect and/or share any of your __personal__ or __device-specific information__ from your device. It's spam-free, ad-free.

## Downloads

The latest CalleeTune binaries are published as GitHub Releases for easy installation and updates. You can download the newest APK from the [GitHub Releases page](https://github.com/TheQuietMonk/CalleeTune_TheApp/releases).

CalleeTune isn't available on Google Play Store due to the stringent requirements of Google for individual developers. We also have a [YouTube channel](https://www.youtube.com/channel/UCFUWgI6c6l95qxC5chfMskg) to post regular updates. 

---

## System Requirements

* **Operating System:** Tested to work reliably on Android 14 and higher. You can try to use it on lower versions, but, it may not work as expected, and no support would be provided for them. The app has been tested on 3 different OEM skins: Samsung _OneUI_, Xiomi _MIUI_ & _HyperOS_, and Vivo _FunTouch_. 

---

## App Demo

Watch CalleeTune in action to see how easy it is to configure your custom ringtone experience:

[Watch the setup guide](./videos/CalleeTune_Setup_Guide.mp4) of the CalleeTune for the first-time installation. Here is the same on [YouTube](https://youtube.com/shorts/MmawU4CuEXY?feature=share).

Checkout CalleeTune in action [here](./videos/CalleeTune_Playback_Demo.mp4) or on [YouTube](https://youtube.com/shorts/WQlGNEYTQNM?feature=share).


---

## User Interface (UI) Guide

CalleeTune is designed with a straightforward interface so you can configure your ringtone in seconds. It works with your existing set ringtone as well without needing to change it. Below is a brief of the every setting from the screen.

### UI Screenshot Gallery

<table>
  <tr>
    <td valign="top" width="400" align="center">
      <img src="images/image_1.jpg" alt="Enable CalleeTune toggle" width="400"><br>
      Fully configured app UI.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_2.jpg" alt="Track status diagnostic box" width="400"><br>
      A sign that all the pieces are in place for CalleeTune to function smoothly.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_3.jpg" alt="Enable ringtone resume toggle" width="400"><br>
      The bottom-right button gives a brief about the required permissions. Some are mandatory while the others are optional depending upon the configuration.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_4.jpg" alt="Enable playback in DND toggle" width="400"><br>
      CalleeTune would be disabled if any of the mandatory permissions are either missing or revoked. This is indicated as a notification during an incoming call to fix.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_5.jpg" alt="Select audio button" width="400"><br>
      Missing phone call permission.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_6.jpg" alt="Missing phone & audio access permission" width="400"><br>
      Missing phone and audio permission.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_7.jpg" alt="Missing phone call logs access permission" width="400"><br>
      Missing phone call logs access permission. Required only if per-contact-rigntone feature is enabled.
    </td>
  </tr>
  <tr>
    <td valign="top" width="400" align="center">
      <img src="images/image_8.jpg" alt="Missing contacts access permission" width="400"><br>
      Missing phone contacts access permission. Required only if per-contact-rigntone feature is enabled.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_9.jpg" alt="Default CallerId" width="400"><br>
      Request to set CalleeTune as default caller ID app. Required only if per-contact-rigntone feature is enabled.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_16.jpg" alt="Set as ringtone button" width="400"><br>
      CalleeTune notifies the user if any of the critical permissions are missing, and provides means to fix them.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_10.jpg" alt="Call Screening permissions missing" width="400"><br>
      Missing Call Screening permission. Revocation of this permission would play default ringtone even if a per-contact-feature is enabled.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_13.jpg" alt="Contact assigned a ringtone" width="400"><br>
      Per-contact feature not only allows a separate ringtone to a specific contact, but, also allows resumable playback for the same.
    </td>
    <td valign="top" width="400" align="center">
      <img src="images/image_14.jpg" alt="Contacts listings" width="400"><br>
      Manage contacts page lists the contacs with ringtones other than the default ringtone.
    </td>
  </tr>
</table>

### 1. Enable CalleeTune Toggle
* **Purpose:** The master switch. When enabled, it allows CalleeTune to actively intercept incoming calls and play your favourite music. 

### 2. Track Status Diagnostic Box
* **Purpose:** A dynamic status box that lets you know whether the app is ready. It displays your currently active ringtone, warns if no valid track is configured, or alerts if the app failed to set the ringtone.

### 3. Enable Ringtone Resume Toggle
* **Purpose:** The reason CalleeTune is created in the first place. When toggled ON, CalleeTune remembers exactly where your ringtone stopped playing during your last incoming phone call and will resume from that exact second on your next incoming call. If OFF, the playback starts from the beginning on every call, just like your normal ringtone. _**Recommended**_: Keep this ON. Otherwise, what is the point of having this app? :wink:

### 4. Enable Playback in DND Toggle
* **Purpose:** This setting allows your custom ringtone to bypass system silence, i.e. DND-mode, ensuring your audio plays even when your device is set to "Do Not Disturb" mode, respective the user-set DND settings. This is optional. Keeping this OFF, while keeping the app enabled, would make CalleeTune to work only outside DND-mode. In DND-mode, the app would let native Android handle the ringtone.

### 5. Track Progress Indicator
* **Purpose:** A simple text readout that shows your current resume position alongside the total duration of your loaded audio track. At the end-of the track, the playback starts allover again.

### 6. Select Audio Button
* **Purpose:** Lets you directly select an audio file you want to use as your system ringtone.

### 7. Preview (Play/Pause) Button
* **Purpose:** Audio preview of the selected file.

### 8. Set As Ringtone Button
* **Purpose:** Registers your selected audio track as your official device ringtone. Note that even if you remove the app for some reason (but, kindly provide your feedback here under "Issues" for my knowledge and consideration), the ringtone set via this would continue to remain your system ringtone. 

### 9. Reset Position Button
* **Purpose:** Instantly resets the saved "resume" playback position back to the very beginning (00:00) of the audio.

### 10. Floating Action Buttons (Bottom of the Screen)
* **About ('_i_'):** Basic app info which would be very helpful should you decide to report any issues or features.
* **Permissions Info (Lock Icon):** Details all the system permissions the app requires.
* **Permission Alert (Cloud/Error Icon):** This icon flashes red to alert you if your device is missing any critical system permissions. Tapping it opens a tracker to help you fix the missing access.

### 11. Feature - Assigning separate ringtone per-contact
* **Purpose:** This feature mimics the native Android feature that allows assigning a contact its own ringtone that is different from the default ringtone. In addition, this feature allows control for resumable playback of the assigned ringtone for each contact. The feature consists of three buttons: **(1)** Feature enable-disable to the left; **(2)** The centre button that lets user assign a unique ringtone to a contact; **(3)** Right-most button allows user to manage contacts that have been assigned separate ringtone through this app.
---

## Permissions Explained

To make features like call-interception and ringtone-resuming possible, CalleeTune needs special access to certain parts of your Android device. We believe in total transparency. Here is exactly what **CalleeTune** requests and why:

* **Phone & Call State (Mandatory):** Required to detect an incoming call for the app to correctly time the ringtone playback.
* **Audio & Media (Mandatory):** Necessary to access your device's storage to load and play your selected favorite audio files.
* **Notifications:** Needed to ensure that the app functions smoothly and reliably in the background when a call arrives. Not mandatory, but, recommended. The app would notify if any of the critical permissions are revoked in the background, especially in power-saving modes, by OEM skins.
* **Battery Optimisation:** Android often aggressively shuts down background apps to save battery. This permission ensures the system doesn't kill CalleeTune, so you never miss a ring.
* **App Hibernation (Auto Revoke):** Optional, but, highly recommended. Android automatically revokes background permissions from apps you haven't opened in a few months, while CalleeTune mostly works in the background. This prevents it from quietly breaking if you haven't opened the app in a while. 
  * *Note for Xiaomi Users:* MIUI and HyperOS completely throttle apps working in the background in ultra power-saving mode, even when mandatory permissions are granted. You must go to `Settings -> Apps -> Background autostart` and enable the CalleeTune toggle manually while configuring the app. Refer [this guide](https://dontkillmyapp.com/xiaomi) for more details.
* **Do Not Disturb (DND) / DND Alarms:** Only requested if you explicitly enable the "Playback in DND" feature. It allows the app to bypass device silence. If denied, the app simply remains silent during DND mode and let Android handle the ringtone playback.

* **Call Screening, Contacts and Call Logs:** Required for per-contact ringtone assigment. These three permissions together are required to determine whether the incoming caller is known and if it has been assigned a separate ringtone.
---

## Bug Reports & Feature Requests

Encountered a bug or have an idea for a new feature? I want to hear about it!

Please use the **[Issues](https://github.com/TheQuietMonk/CalleeTune_TheApp/issues)** tab at the top of this repository to submit a ticket. When submitting a bug report, please include your device model, Android version, and steps to reproduce the issue.

If you want a new feature, I would recommend starting a new discussion under **[Discussions](https://github.com/TheQuietMonk/CalleeTune_TheApp/discussions)** before raising it under issues. Similarly, prefer using **[Q&A](https://github.com/TheQuietMonk/CalleeTune_TheApp/discussions/categories/q-a)** under **[Discussions](https://github.com/TheQuietMonk/CalleeTune_TheApp/discussions)** for a query before directly reporting under **[Issues](https://github.com/TheQuietMonk/CalleeTune_TheApp/issues)** if you are not sure whether it's a bug.
