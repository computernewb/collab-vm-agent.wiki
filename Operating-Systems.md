Here is a list of operating systems the Agent has been tested on, and where it will work and where it won't. 

The Agent is also only tested on NTFS drives but nevertheless it fully works on FAT, FAT32 and ReFS.

Agent requirements:
* Windows 2000 RTM or above. 
* 486 or higher (for your sake however, make it a Pentium 2 at absolute minimum)
* 64 MB of RAM (probably should use 128 MB.)

Recommended: 
* Windows XP SP2 or above.
* -cpu host (KVM) OR -cpu core2duo (Non-KVM)
* 256 MB of RAM

**Compatible with**: Windows 2000 RTM (December 15, 1999) - Windows Server 2016 RTM (October 12, 2016)

# Microsoft Windows
## Windows 1.00 - Windows 3.0
Working: **Are you serious?**

Unless somebody adds compatibility to this themselves, these operating systems will never be supported.

## Windows 3.1
Working: **NO**

Windows 3.1 compatibility has been thought of, but will more likely than not never be officially implemented (unless someone adds compatibility to this OS.)

## Windows NT 3.1-3.51
Working: **NO**

Agent has several API calls not present in Windows NT 3.1, 3.5 and 3.51, and thus cannot be supported (and probably never will be, unless someone adds compatibility to this OS). 

## Windows NT 4 
Working: **NO**

Few missing API calls but it might be supported in the future, as the changes needed look minimal.

## Windows 95
Working: **?**

Untested.

## Windows 98/98 SE
Working: **Possibly**

Haven't tested file uploading yet but the loader runs and stays open on Windows 98 First Edition. Windows 98 SE but if 98 FE works I can't imagine why SE wouldn't.

## Windows 2000
Working: **YES**

Use standard ports. RTM to SP4 seem to work OK. Only tested on Professional but should work with Server/Advanced Server editions also.

## Windows Millennium Edition
Working: **?**

Untested, should work though.

## Windows XP

Working: **YES**

Use standard ports if you are on RTM or SP1, otherwise use Virtio on SP2 and SP3 for much faster uploads (or use standard ports if you really want). Works great. Virus Farm Node 1 runs Windows XP SP3. Works fine on Professional and Home editions. SP2 and above are fully supported by the Agent.

## Windows Server 2003
Working: **YES**

Use standard ports on all versions. 

## Windows Server 2003 R2
Working: **YES**

Use standard ports if you are on SP1 or RTM, otherwise use Virtio serial ports for much faster uploads on SP2. Works great. Only tested on Standard but it should work fine on Enterprise and other editions.

## Windows Server 2003 x64 Edition 

Working: **YES**

Same instructions as Windows Server 2003


## Windows Server 2003 R2 x64 Edition 

Working: **YES**

Same instructions as Windows Server 2003 R2

## Windows XP Professional x64 Edition

Working: **YES**

If your on SP2,  you can use Virtio serial ports for much faster uploads, or you can just use standard serial ports. On SP1 and RTM, use Standard ports. Works great.

## Windows XP Tablet PC Edition

Working: **YES**

Works just fine. Can use Virtio serial ports or standard serial ports.

## Windows XP Media Center Edition

Working: **YES**

Works just fine. Can use Virtio serial ports or standard serial ports.

## Windows Fundamentals for Legacy PCs

Working: **YES**

Stripped down version of Windows XP. Works just fine. Can use Virtio serial ports or Standard serial ports.

## Windows Home Server 2007 

Working: **YES**

"Home Server" version of XP. Works fine. Use Virtio Serial Ports for faster upload

## Windows XP Embedded

Working: **YES**

Stripped down version of XP for Embedded systems. Use standard serial ports on all versions.

## Windows Vista

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows Vista is fully supported by the Agent; all service packs (RTM, SP1, and SP2) are known to work with it. Runs great. Tested on Ultimate but it should work with every other version. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows Server 2008

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows Server 2008 is fully supported. All service packs (RTM, SP1, SP2) are known to work with it. Runs great. Tested on Standard but should work on Enterprise, Datacenter, etc.  **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows 7

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows 7 is fully supported. RTM and SP1 will work, SP1 is recommended of course. Runs great. Tested on Ultimate, but it should work with any version. Node 3 on the Virus Farm runs Windows 7 Ultimate SP1. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows Thin PC

Working: **YES**

You can use Virtio serial ports here, but you can use standard serial ports if you really want to. Windows Thin PC works just fine with the loader and is supported by the Agent. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows Server 2008 R2

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows Server 2008 R2 is fully supported. RTM and SP1 will work, SP1 is recommended of course. Runs great. Tested on Standard, but it should work with any version.  **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows 8

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows 8 is fully supported although we highly recommend using Windows 8.1 (of course you don't have to.) The official release will work great. Tested only on Pro but it should work with Enterprise. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows RT

Working: **NO**

Windows RT is ARM and thus will not work. (Windows RT also can't run on QEMU which is required anyway.)

## Windows Server 2012

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows Server 2012 is fully supported and works great. Only tested Standard but it should work on all other versions. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows 8.1

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows 8.1 is fully supported. Works great. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows Server 2012 R2

Working: **YES**

You can use Virtio serial ports on all versions, but you can use standard serial ports if you really want to. Windows Server 2012 R2 is fully supported and works great. Only tested Standard but it should work on all other versions. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows 10

Working: **YES**

You can use Virtio serial ports on all versions but you can use standard serial ports also. Windows 10 is also fully supported, and it works great. Tested Windows 10 Anniversary Update but previous unupdated versions are known to work. Only tested on Pro but should also work on Home and Enterprise. **NOTE:** Make sure to disable UAC (or UAC will prompt permission to run the agent loader).

## Windows Server 2016 

Working: **YES**

Oddly I've had the loader crash on this OS for no reason, but it only happened once so I'm not sure if it was actually a loader or the VM being weird. Nonetheless it runs absolutely fine and is fully supported by the Agent.

# Other operating systems

Non-Windows operating systems are NOT officially supported, nevertheless they will be listed here. Some variants of Windows are also listed.

## MicroXP

Working: **YES**

If you want a very minimal OS that the loader will work on, choose this one. You can use Virtio ports or standard ports.

## Linux

Working: **NO**

The Loader is coded in Pure Win32 API and thus cannot actually be ported to Linux without a complete rewrite of the software. This is unlikely to ever happen unless someone else does it. You also cannot run it in Wine (read below).

## ReactOS 

Working: **PARTIALLY**

The loader DOES run and work on ReactOS; but it is VERY crashy and quite unstable. The upload file button doesn't always appear and the heartbeat sometimes randomly fails causing random resets. The loader also occasionally causes ReactOS to lock up or BSOD. Virtio serial ports won't work; use standard ports. Loader WILL run on ReactOS 0.3, but we highly recommend using ReactOS 0.4. ReactOS isn't supported by the agent at this time, due to high instability, but might be in the future.

## Wine

Working: **NO**

While the loader DOES run on ReactOS, the loader seems to freeze up and never connect on Wine, whether using standard ports or Virtio ports. It wouldn't be very pointful anyway since only Windows applications could be ran.

## Windows XP Gold

Working: **YES**

The greatest version of Windows XP ever created. Node 2 runs this OS. You can use Virtio ports or standard ports.

## Windows Preinstallation Environment (PE)

Working: **PARTIALLY**

Yes, the Loader runs on Windows PE. I really don't recommend it though as when PE runs out of memory it tends to behave rather weirdly. I've also had the loader crash randomly for no apparent reason under it.

## Betas
Betas aren't officially supported but they'll be listed here anyway.

## Windows NT 5

Working: **?**

Untested.

## Windows "Neptune"

Working: **?**

Untested. Since it's based on Win2000 RTM, it might work(?)

## Windows Whistler

Working: **PARTIALLY**

Some builds it works, some it won't. I've had much better luck with later builds.  Use standard ports.

## Windows Longhorn

Working: **YES**

Seems to work on both the early Longhorn and the rebooted Longhorn builds. 

## Windows 7 Beta

Working: **YES**

Seems to work alright on Build 6780 and 7000. Since it works on these builds and Vista in general I don't see why it wouldn't work on earlier versions, but your mileage may vary. 