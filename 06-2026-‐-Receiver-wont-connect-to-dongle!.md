> **Historical advisory for May–June 2026 hardware.** The paths below use the original UI. On the current wide source build, the firmware panels moved from Debug to [Settings → Flash](UI-Settings-Page#flash). Check the [current image requirements](Firmware-Downloads) before relying on a historical release.

With some hardware shipped in May/June 2026, a dongle that has the RF address entropy mask turned on (dongle **v20 and later normal builds**: v21, v26, v28, v29, and source v30) cannot hear a receiver that predates the mask (**v23 and older**). The mask landed in dongle v20 / receiver v24. Dongle v21 is the `startload` parser fix on top of that mask; it is not a separate radio change. Because receivers are most easily updated over the air, a dongle that has already moved to a mask-on build cannot reach them to do that update. The workaround is a **rescue dongle** with the mask compiled out ([v25](Firmware-Dongle-v25) or [v27](Firmware-Dongle-v27)), described below.


**Note!**
If the dongle is already on a mask-on build, do not Flash Latest on the dongle again until the receivers have been OTA'd. Flash Latest on a receiver downloads the hosted receiver binary ([v25](Firmware-Receiver-v25) today). You are likely here because the dongle already updated, so: 

### Step 1 - Download the 'fix' dongle firmware
There is a special version that is compatible with the old receivers, download it from [here](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v27.bin) and note it's location. 

### Step 2 - Flash the dongle with this

Navigate to **Settings -> Debug -> Base firmware update** (called *Dongle firmware update* in older builds) and click "Open flasher"
<img width="1636" height="710" alt="image" src="https://github.com/user-attachments/assets/af20d563-b855-49bb-8e4d-5a2bcd4060c0" />

Select the firmware you have downloaded above and then click "Start Flash". This should downgrade your dongle to the version compatible with your receiver. 

### Step 3 - Verify connection and OTA flash your Receiver(s)
Ensure your receiver is on and click 'Retry' on the receiver on the Receivers page, ensure that the receiver shows connected on the Ui and there is a white light flashing on the receiver itself (White light == dongle is talking to it).
<img width="650" height="598" alt="image" src="https://github.com/user-attachments/assets/66e160b3-5e44-4167-8af2-1f0709fae277" />


After ensuring it's connected, again navigate to Settings -> Debug -> OTA Firmware Flash. For each receiver affected: 

Click "Flash Latest"
<img width="1610" height="734" alt="image" src="https://github.com/user-attachments/assets/f2f1ffbb-588b-47ef-abb7-b1925fa9aec0" />

The system will download the latest receiver firmware, then will start sending it to that receiver over the RF link. Wait as it reaches 100%. As it's transferring, your receiver will pulse 3 white lights. 
<img width="1552" height="902" alt="image" src="https://github.com/user-attachments/assets/3960c12b-c9da-4d77-a626-aa836ab26831" />

After it is done, you will see the receiver restart, and the update process eventually fail. This is okay, this is because the receiver is now on the newer protocol that expects the newer dongle version. Wait for the UI to throw an error, and when it does exit.
<img width="1580" height="932" alt="image" src="https://github.com/user-attachments/assets/ba1040e0-20c0-4563-91d8-3e062b294731" />


### Step 4 - Update Dongle to latest

In the Base firmware update panel on that same page, simply click "Flash Latest". This will update the dongle to the latest version.
<img width="2028" height="500" alt="image" src="https://github.com/user-attachments/assets/79178cdf-3a06-42a2-b127-f71bee8d25f6" />

After the update, turn each receiver on/off, and then on the receivers page, hit "Reload" on each. You should see them connect. You're done!

### Sorry
Sorry that I made a non-backwards compatible change right in the middle of shipping out a batch of test hardware....
