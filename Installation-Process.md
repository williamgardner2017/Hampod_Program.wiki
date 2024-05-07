* Go through steps of the installation process here. 

## Installation Process
There are two methods of installation
* The first method is to install the entire system as one bulk file. 
* The second method is to install each Hampod component manually. 

### Plug and Play Install

### Manual Install
1. On a separate computer, install BalenaEtcher. 
2. From the NanoPi Neo Official Card Image site, download Debian-Jessie 4.14 (named "h3-sd-debian-jessie-4.14-armhf-20231107.img.gz"). The link can be found [here](https://drive.google.com/drive/folders/1e4Wfx4CHkoSPDZRQXm3iCkbFSOEFx4pU). 
3. Flash the downloaded Debian-Jessie Image file onto the microSD card using BalenaEtcher. 
4. Plug microSD into NanoPi Neo. 
5. Provide NanoPi with power using power cable and internet with ethernet cable. 
6. Run your computer IP. 
7. Run root@<yourip>. 
8. Create "pi" user by running: 
```console
root@bar:~$ sudo adduser pi
```
9. Go through process of setting up user. 
10. exit the root user by running: 
```console
root@bar:~$ exit
```
11. 
