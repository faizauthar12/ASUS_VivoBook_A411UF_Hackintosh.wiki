# Preparation
## Get the instalation media
I've done it by using recovery install. so head over to [gibMacOS](https://github.com/corpnewt/gibMacOS). I'm not recommending to use Ollarila image due to their modification(they're remvoing second stage install).
burn your instalation media to your flashdisk and overwrite EFI folder with my configuration.

## SMBIOS
first of all you need to set MLB, Serial Number, and UUID. I've been removed it from config.plist so nobody could conflicting with mine. head over to [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate new one.

# Post Install
After finishing the instalation you may need to disable certain stuff that doesn't work on hackintosh.

`sudo pmset autopoweroff 0 '

`sudo pmset powernap 0 `

`sudo pmset standby 0 `

`sudo pmset proximitywake 0 `

explanation quoted from dortania guide :
1. Disables autopoweroff: This is a form of hibernation
2. Disables powernap: Used to periodically wake the machine for network, and updates(but not the display)
3. Disables standby: Used as a time period between sleep and going into hibernation
4. Disables wake from iPhone/Watch: Specifically when your iPhone or Apple Watch come near, the machine will wake