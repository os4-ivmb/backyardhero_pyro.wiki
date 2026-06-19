With some test hardware shipped in May/June, if the receivers have not been updated, there is a condition where the dongle will update with a new firmware (>= v21) that is not compatible with receivers (<= v23). Because receivers are most easily updated via the UI over the wireless link, this forces users to manually flash receivers over USB which is difficult. There is, however a workaround using the UI. That will be described here. 

If you already have dongle v21 installed, DO NOT AUTO UPDATE IT! You can click the Auto-update button in Settings -> Debug -> OTA firmware flash. Simply select each receiver, and apply the most recent firmware. This will automatically download the firmware from the internet and send it over the RF link to the receiver to update. But you're likely here because it auto updated so: 

### Step 1 - Download the 'fix' dongle firmware
There is a special version that is compatible with the old receivers, download it from [here](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v27.bin) and note it's location. 

### Step 2 - Flash the dongle with this
