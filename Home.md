# Welcome to the Windows-3.11-DOSBox wiki!

## Why?
The purpose of this project was to provide a flexible and portable Windows 3.11 environment. I initially wanted to just duplicate a system I used commonly circa 1993-94. The included software and hardware specifications closely replicate this experience.

## How?
I've used DOSBox with D-Fend Reloaded to create and export the system state in such a way it should by viable on all DOSBox 0.74x versions on all supported platforms. At a minimum you need a supported version of DOSBox [https://www.dosbox.com/] or D-Fend Reloaded [http://dfendreloaded.sourceforge.net/]. D-Fend offers the simplest path to getting up and running. So run off and download either one now. I'll wait. The Windows 3.11 desktop defaults to 1024 * 768 px at 256 colour depth and as such your host screen should be at least at that geometry.

## What can I do with it?
Well for one you run Windows 3.11 as it was back in '93. I included several application which were my daily drivers which include PageMaker 5.0, Adobe Type Manager and a few fun little games also. The audio subsytem works however I have found that I can cause a crash by following specific steps when playing around with the Creative Labs software controls. MIDI is functional and will also take advantage of host connected external MIDI where present. In my testing I have connected a Casio CTK-3200 MIDI keyboard via USB. On Windows it's possible to capture this via Device Manager as depicted below.

![D-Fend Reloaded MIDI configuration](https://github.com/ashley-au/Windows-3.11-DOSBox/blob/master/Screenshot%20(005).png)

## Anything else?
Up to you really. Was there a Windows 3.x era game/app/util you'd like relive? I had some PageMaker 5.0 art which I could not previously convert to a usable format so I installed the orignial app and Distiller to handle PDF output.

## Win32S
 Included is version 1.30A. I've tested a few different apps with mostly good results. This should not impact upon legacy 16 bit Windows apps. Adding Microsoft Win32s version 1.30A corrects a fault in Adobe Type Manager 3.2 however it also breaks MS Golf 1.0 compatibility. I've subsequently tested MS Golf 2.0 which plays flawlessly, if not slightly quick. I chose not to include this in the resource archive to reduce the file size. If a particular game/app/util won't run with 1.30A installed it's possible version 1.25A might correct the error. Alternatively a 'legacy' edition without the 32 bit code might suffice.

 