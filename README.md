[![CI](https://github.com/asalamon74/pktriggercord/actions/workflows/ci.yml/badge.svg)](https://github.com/asalamon74/pktriggercord/actions/workflows/ci.yml)
[![GitHub release](https://img.shields.io/github/release/asalamon74/pktriggercord.svg)](https://github.com/asalamon74/pktriggercord/releases)
[![Packaging status](https://repology.org/badge/tiny-repos/pktriggercord.svg)](https://repology.org/metapackage/pktriggercord/versions)
[![CodeFactor](https://www.codefactor.io/repository/github/asalamon74/pktriggercord/badge)](https://www.codefactor.io/repository/github/asalamon74/pktriggercord)

# PkTriggerCord

Remote control (tethering) for Pentax DSLR cameras.

After you connect the camera to your PC with the USB cable, you can
control the camera from pkTriggerCord. You can read status
information, you can change several settings, and you can take
pictures. The pictures are stored in the camera's buffer and can be
downloaded to the PC. Pictures are not written on the SD card of
the camera.

## Supported systems

- Linux x86
- Linux arm (Raspberry PI)
- OpenBSD
- Windows
- [Android](http://pktriggercord.melda.info/pktriggercord_android.html)

## Cameras

- Pentax K-x
- Pentax K10D (Samsung GX-10) _<sub>requires firmware 1.20 or later</sub>_
- Pentax K20D (Samsung GX-20)
- Pentax K200D
- Pentax K-7
- Pentax K-r
- Pentax K-5
- Pentax K-m / K2000
- Pentax K-30
- Pentax K-01 (bugs)
- Pentax K-5 II / K-5 IIs
- Pentax K-50 (bugs)
- Pentax K-3 / K-3 II
- Pentax K-500

### Limited support

- Pentax istDS2
- Pentax istDL
- Pentax K100D Super

### Not working

- Pentax istD
- Pentax istDS
- Pentax K110D
- Pentax K100D
- Pentax K-S2

### Testing

*The following cameras are not yet tested, please contact us if you can help.*

- Pentax K-S1

## More info

You can find more info about the project at http://pktriggercord.melda.info

More info about the Pentax SCSI protocol can be found here: https://github.com/asalamon74/pktriggercord/blob/master/pentax_scsi_protocol.md

## Related software

This program is based on [PKRemote for Linux](http://pkremote.sourceforge.net/) and
[PKRemote for Windows](https://sites.google.com/a/pentax.org.pl/tomaszkos/en/pkremote-for-windows) programs.

CPP port of the program: https://github.com/richromano/PKTriggerCPP

Windows tethering for K200D (Using C# port of PkTriggerCord): https://github.com/gvikiev/K-Lab-Open
