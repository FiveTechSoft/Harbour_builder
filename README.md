# Harbour_builder
Harbour builder builds all Harbour flavours automatically using GitHub Actions.

Source repository (built from):
https://github.com/harbour/core

Includes automated Windows builds for both **Embarcadero BCC 7.70 (32/64)** and **Embarcadero BCC 7.80 (32/64)** (fetched via private CI secrets without redistributing the compiler), plus MinGW, MSVC, Clang, Zig, Open Watcom, Linux and macOS.

Website:
https://fivetechsoft.github.io/Harbour_builder/

If you want to download all of them in one single zip file to unzip at c:\harbour please download this:

https://www.fivetechsoft.com/files/harbour/harbour_all.zip

For Linux please review this action file:

https://github.com/FiveTechSoft/Harbour_builder/blob/master/.github/workflows/harbour_ubuntu_64.yml
