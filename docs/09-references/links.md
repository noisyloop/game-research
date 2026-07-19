# Flat link index

A deduplicated, flat list of every external URL cited in the repository, for
convenient link-checking. Grouped only loosely; the annotated versions live in each
chapter and in [`README.md`](README.md).

> **Note on fetching.** Several authoritative hosts (Microsoft Learn,
> controllers.fandom.com, psdevwiki, some raw GitHub blobs, a few vendor PDFs and
> DEF CON media links) intermittently return HTTP 403 to automated fetchers even
> though they load fine in a browser. If you script link-checking, expect false
> negatives from these and verify manually.

## Standards
- https://www.usb.org/hid
- https://www.usb.org/sites/default/files/hid1_11.pdf
- https://www.usb.org/document-library/usb-20-specification
- https://www.bluetooth.com/specifications/specs/
- https://www.w3.org/TR/gamepad/
- https://w3c.github.io/gamepad/
- https://wicg.github.io/webhid/
- https://wicg.github.io/webusb/

## Platform / OS
- https://learn.microsoft.com/gaming/gdk/docs/features/common/input/overviews/input-overview
- https://learn.microsoft.com/windows/win32/xinput/xinput-and-directinput
- https://learn.microsoft.com/windows/win32/xinput/xinput-game-controller-apis-portal
- https://learn.microsoft.com/windows/win32/api/xinput/ns-xinput-xinput_gamepad
- https://learn.microsoft.com/windows-hardware/drivers/hid/hid-architecture
- https://learn.microsoft.com/uwp/api/windows.gaming.input
- https://docs.kernel.org/input/input.html
- https://docs.kernel.org/input/event-codes.html
- https://docs.kernel.org/input/uinput.html
- https://docs.kernel.org/hid/hidintro.html
- https://www.kernel.org/doc/html/latest/hid/hidraw.html
- https://wiki.archlinux.org/title/Gamepad
- https://developer.apple.com/documentation/gamecontroller
- https://developer.apple.com/documentation/gamecontroller/gccontroller
- https://developer.apple.com/documentation/gamecontroller/supporting-game-controllers
- https://wiki.libsdl.org/SDL3/CategoryGamepad
- https://wiki.libsdl.org/SDL3/SDL_AddGamepadMapping
- https://github.com/mdqinc/SDL_GameControllerDB
- https://www.libsdl.org/

## Browser
- https://developer.mozilla.org/docs/Web/API/Gamepad_API
- https://developer.mozilla.org/docs/Web/API/Gamepad_API/Using_the_Gamepad_API
- https://developer.mozilla.org/docs/Web/API/Gamepad/mapping
- https://developer.mozilla.org/docs/Web/API/GamepadHapticActuator
- https://developer.mozilla.org/docs/Web/API/WebHID_API
- https://developer.mozilla.org/docs/Web/API/WebUSB_API
- https://developer.chrome.com/docs/capabilities/hid
- https://developer.chrome.com/docs/capabilities/usb
- https://github.com/WICG/webhid
- https://github.com/WICG/webusb
- https://hacks.mozilla.org/2020/07/securing-gamepad-api/
- https://caniuse.com/webhid
- https://caniuse.com/webusb

## Drivers & RE projects
- https://github.com/torvalds/linux/tree/master/drivers/hid
- https://github.com/torvalds/linux/blob/master/drivers/hid/hid-playstation.c
- https://github.com/torvalds/linux/blob/master/drivers/input/joystick/xpad.c
- https://github.com/chromium/chromium/tree/main/device/gamepad
- https://github.com/medusalix/xone
- https://github.com/medusalix/xow
- https://github.com/atar-axis/xpadneo
- https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering
- https://github.com/nondebug/dualsense
- https://sensepost.com/blog/2020/dualsense-reverse-engineering/
- https://www.psdevwiki.com/ps4/DS4-USB
- https://www.psdevwiki.com/ps4/DS4-BT
- https://www.psdevwiki.com/ps5/DualSense

## RE tooling
- https://wiki.wireshark.org/CaptureSetup/USB
- https://desowin.org/usbpcap/
- https://github.com/DIGImend/usbhid-dump
- https://gitlab.freedesktop.org/libevdev/hid-tools
- https://github.com/libusb/hidapi
- https://eleccelerator.com/usbdescreqparser/
- https://www.bluez.org/
- https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE
- https://github.com/greatscottgadgets/ubertooth
- https://ghidra-sre.org/
- https://github.com/NationalSecurityAgency/ghidra
- https://www.pentestpartners.com/security-blog/taming-the-dragon-reverse-engineering-firmware-with-ghidra/
- https://wrongbaud.github.io/posts/writing-a-ghidra-loader/

## Hardware
- https://tech.alpsalpine.com/e/products/detail/RKJXV122400R/
- https://tech.alpsalpine.com/assets/products/catalog/rkjxk.en.pdf
- https://www.ifixit.com/News/60702/
- https://www.ifixit.com/Teardown/PS5+Controller+Trigger+Teardown/158397
- https://www.ti.com/lit/pdf/slia086
- https://www.ti.com/lit/ds/symlink/drv5055.pdf
- https://www.gulikit.com/
- https://www.gamerfinger.com/ostick.html
- https://support.focusattack.com/hc/en-us/articles/360045635412
- https://www.mayflash.com/product/SANWA_OBSF_30_Original_Push_Button.html
- https://wooting.io/post/what-are-hall-effect-keyboard-switches
- https://patents.google.com/patent/US20180345136
- https://www.memsjournal.com/2011/01/
- https://pmc.ncbi.nlm.nih.gov/articles/PMC9571586/
- https://www.mdpi.com/1424-8220/16/6/864
- https://www.digikey.com/en/articles/apply-sensor-fusion-to-accelerometers-and-gyroscopes
- https://www.techradar.com/news/meet-the-minds-behind-nintendo-switchs-hd-rumble-tech
- https://www.microcontrollertips.com/tear-down-playstation-5-dualsense-controller-faq/
- https://actronika.medium.com/dualsense-towards-realistic-haptics-117210089a52
- https://ww1.microchip.com/downloads/en/AppNotes/atmel-42059-joystick-game-controller-reference-design_application%20note_at01095.pdf
- https://arxiv.org/pdf/1612.08227

## Mods / tools / open hardware
- https://partner.steamgames.com/doc/features/steam_controller
- https://partner.steamgames.com/doc/api/ISteamInput
- https://github.com/nefarius/ViGEmBus
- https://github.com/nefarius/HidHide
- https://github.com/Ryochan7/DS4Windows
- https://github.com/x360ce/x360ce
- https://www.rewasd.com/
- https://joytokey.net/
- https://github.com/AntiMicroX/antimicrox
- https://github.com/OpenStickCommunity/GP2040-CE
- https://gp2040-ce.info/
- https://qmk.fm/
- https://github.com/qmk/qmk_firmware
- https://get.vial.today/
- https://github.com/vial-kb/vial-qmk
- https://github.com/HandHeldLegend/HOJA-LIB-RP2040
- https://github.com/jfedor2/hid-remapper
- https://www.hitboxarcade.com/
- https://www.brookgaming.com/
- https://www.mayflash.com/

## Security
- https://srlabs.de/bites/usb-peripherals-turn/
- https://shop.hak5.org/products/usb-rubber-ducky
- https://usbguard.github.io/
- https://www.bastille.net/research/vulnerabilities/mousejack/
- https://www.mousejack.com/
- https://www.bastille.net/research/vulnerabilities/keysniffer/
- https://github.com/mame82/UnifyingVulnsDisclosureRepo
- https://nvd.nist.gov/vuln/detail/CVE-2016-2494
- https://www.easy.ac/
- https://www.battleye.com/
- https://www.vanguard.riotgames.com/
- https://www.callofduty.com/blog

## Legal / ethics
- https://www.copyright.gov/1201/
- https://www.eff.org/issues/coders/reverse-engineering-faq
