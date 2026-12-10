# Changes in can4vscp-kelvin-1wire

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Documentation: removed docs/start.md, an old start page with broken links that was not in the menu
- Documentation: replaced dead links and restored missing pictures

## v1.1.0 - 2026-12-09

- Build with XC8 v4.00 (was XC8 1.21). The peripheral library (plib) is not part of newer XC8 versions: the Timer0, A/D converter, data EEPROM and other functions the firmware used are now in xc8-compat.c. They do what the plib functions did, with the same constants
- The interrupt routine is now at the high priority vector (0x808 behind the bootloader). Interrupt priorities are not enabled, so all interrupts go there; before, the routine was at the low priority vector and was reached by running through empty flash
- On the PIC18F26K80 the ECAN receive flags are read from PIR5 (the PIC18F2580 has them in PIR3)
- vscp-firmware.c and its headers are taken from vscp-firmware/src (the common folder was renamed); the old vscp-firmware/pic/common folder is no longer on the include path, because its inttypes.h conflicts with the compiler's
- vscp_compiler.h and vscp_projdefs.h are renamed vscp-compiler.h and vscp-projdefs.h, the names vscp-firmware.h includes
- The Relocated_26K80 configuration is compiled as C99 like the others (it was C90, where the // comments in main.c do not work)
- Fixed firmware bugs: temperature 8 calibration registers outside the EEPROM table (writes went to ROM codes), calibration used EEPROM addresses as values, reset pulse/presence registers read from raw register numbers with wrong operator precedence, decision matrix flags read from the originating address byte, unused registers read uninitialised data, register pages used reported as 1, decision-matrix CAN filter read from the wrong EEPROM and built wrongly.
- Corrected spelling in documentation, MDF and comments, the CAN4VSCP bus name and mailto links.
- Updated license to CERN (af3c6ac)
- Changed license to MIT (302c5ff)
- Updated docs (6ce9bd3)
- Moved images folder to docs (d560ed2)
- Added start for updated docs (aede178)
- Converted schema to kicad (4505f85)
- Updated jquery (e45e458)
- Added comment about floating point byte order (e24b0ce)
- Updated mdf with firmware links (2c6d0c9)

## v1.0.0 - 2020-05-15

- Updated README (39b4b98)
- Removed BIG pidcture (a31fdcc)
- Decreased log size (e94a3c1)
- Changed init. timer from 250 ms to 2500 ms (291c762)
- Support for 26K80 (021283f)
- Updated dates (d3aea4b)
- Added new link to bit timing (dd1f04d)
- Discovey working and in place (872a535)
- Search algorithm in place (79f98ba)
- RA4 set to input to prevent collision with VCAP circuits in PIC18F2580. Brown out raised to maximum (3V & 4.6V). Valuable input from Anders Forsgren, AJE Electronics AB. (0302b28)
- Code in place (04eef90)
- Read writes in place (47e2bf5)
- All register defines in place (5306643)
- Fixed ignore list (994b031)
- :q (9db7b72)
- MDF in place (fdb65a2)
- First mdf (74f280b)
- Adding some stock images (69c4e0a)
- Added small poinout (8721a5f)
- Added pinout picture (c2d2725)
- Added register definitions (24e2c56)
- Added register definitions (07587b1)
- I/O handling in place (3468884)
- Rev B of schema removed +V to Vcap (096690d)
- Changed value of C14 to 10uF (bc8449e)
- Fixed multichannel for 1-wire code (7df277f)
- fix (aea5c33)
- DS1820 code (dafdb85)
- Compiles (but does not work yet) (d739f83)
- Adding initial files (f8a350c)
- Setting up the project (a2fe919)
- Updated readme and license (32dd20c)
- Changed license to Artistic License 3.0 (42c0d47)
- Initial checkin (95b5b42)
- Initial commit (22a8706)
