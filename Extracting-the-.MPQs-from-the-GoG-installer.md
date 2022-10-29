## Download GoG's Diablo offline installer

## Install binary if available  

Get the latest Windows release from [Innoextract Github](https://github.com/dscharrer/innoextract/releases/latest)  
Ubuntu 20.04 and up you can install with `sudo apt install innoextract`  
For macOS you can use [homebrew](https://brew.sh): `brew install innoextract`  
For [Android](#android) and [iOS](#iOS) follow the directions at the bottom of the page 

## Install required dependencies for innoextract compilation

### innoextract requirements

From the innoextract [official install instructions](http://constexpr.org/innoextract/install) the stated dependencies are (taken verbatim and then edited):

1. a C++ compiler
2. CMake >= 2.8 or newer
3. Boost >= 1.37 (including development headers)
4. liblzma (from xz-utils, including development headers)
5. iconv (optional, via glibc, uClibc, or a separate libiconv)

### Ubuntu

These dependencies can be installed on an Ubuntu system with the following command (as detailed on the innoextract [official install instructions](http://constexpr.org/innoextract/install) page):

```
sudo apt install build-essential cmake libboost-all-dev liblzma-dev
```

### Other Operating Systems

Please consult your operating system's documentation and related texts for information on how to install the required dependencies.

## Install the latest git snapshot of innoextract

On Linux systems, and other similar systems, issue the following commands in your terminal:

```
git clone https://github.com/dscharrer/innoextract.git
cd innoextract/cmake/
cmake ..
make
sudo make install
```

Please note that this requires that git be installed on your system.

## Check innoextract version

The innoextract version must be >= 1.8 for it to be able to extract the MPQ from the GOG Diablo installer.

`innoextract --version`

Should return something similar to the following:

```
innoextract 1.8-dev + 08b1ee8
Extracts installers created by Inno Setup 1.2.10 to 6.0.2
```

## Get information about the GOG Diablo installer

In a terminal, run the following command: `innoextract --info 'setup_diablo_1.09_hellfire_v2_(30038).exe'` (adjust file name as appropriate)

This should return:

```
Inspecting "Diablo + Hellfire" - setup data version 5.6.2 (unicode)

Languages:
 - en-US

GOG.com game ID is 1412601690

Setup is not passworded!

```

## Extract DIABDAT.MPQ and the four Hellfire .MPQs from the installer

Linux: `innoextract -I DIABDAT.MPQ -I hellfire.mpq -I hfmonk.mpq -I hfmusic.mpq -I hfvoice.mpq 'setup_diablo_1.09_hellfire_v2_(30038).exe' && mv hellfire/h*.mpq ./ && rmdir hellfire`  

Windows: `innoextract -I DIABDAT.MPQ -I hellfire.mpq -I hfmonk.mpq -I hfmusic.mpq -I hfvoice.mpq setup_diablo_1.09_hellfire_v2_(30038).exe && move hellfire\h*.mpq .\ && rmdir hellfire`  

```  
Extracting "Diablo + Hellfire" - setup data version 5.6.2 (unicode)  
 - "DIABDAT.MPQ" [en-US]  
 - "hellfire/hellfire.mpq" [en-US]  
 - "hellfire/hfvoice.mpq" [en-US]  
 - "hellfire/hfmusic.mpq" [en-US]  
 - "hellfire/hfmonk.mpq" [en-US]  
Done.  
```  

## Copy the extracted MPQs to the required location  

Linux: `cp /some/path/*.mpq /some/new/path/`  
macOS: `cp *.[mM][pP][qQ] ~/Library/Application\ Support/diasurgical/devilution`  
Windows: `copy c:\some\path\*.mpq c:\some\new\path\`  

# Android

_Note: In Android 13, UserLAnd and File Manager + cannot be used this way due to restrictions on storage permissions.
       If you have Android 13, skip ahead to the [Android 13](#android-13) instructions below._

Open DevilutionX then close it  

Login to GOG.com and download the [Diablo_Setup.exe](https://www.gog.com/downloads/diablo/en1installer0)  

Download and Open [UserLAnd](https://play.google.com/store/apps/details?id=tech.ula&hl=en_US&gl=US)  
Click Ubuntu to install and select terminal  
Install innoextract  
`sudo apt install innoextract`

Download and Open [File Manager +](https://play.google.com/store/apps/details?id=com.alphainventor.filemanager)  
Go to Storage/Download  
Copy or Move setup_diablo_1.09_hellfire_v2_(30038).exe to Storage/Android/Data/tech.ula/files/storage  
(When opening the Data folder for the first time you will need to press OK and USE THIS FOLDER and ALLOW)  

Go back to UserLAnd  
Go to /storage/internal and extract the MPQs  
`cd /storage/internal && innoextract -I DIABDAT.MPQ -I hellfire.mpq -I hfmonk.mpq -I hfmusic.mpq -I hfvoice.mpq 'setup_diablo_1.09_hellfire_v2_(30038).exe' && mv hellfire/h*.mpq ./ && rmdir hellfire`

Go back to File Manager +  
Copy or Move all MPQs to Storage/Android/data/org.diasurgical.devilutionx/files  

Open DevilutionX

## Android 13

Login to GOG.com and download the [Diablo_Setup.exe](https://www.gog.com/downloads/diablo/en1installer0)  

Download and install [Termux](https://termux.dev/en/) either using [F-Droid](https://f-droid.org/en/packages/com.termux/) or the APKs from their [GitHub releases](https://github.com/termux/termux-app/releases)  
_DO NOT install the [deprecated](https://github.com/termux/termux-app#google-play-store-deprecated) version from the Google Play Store, as it will not work_  
Open Termux, run the `termux-setup-storage` command, and grant permissions to access storage  
Enter the `pkg install innoextract` command to install innoextract  

Now run the following commands in Termux to extract the MPQ files to `/sdcard/DevilutionX`

```
mkdir /sdcard/DevilutionX
cd /sdcard/DevilutionX
innoextract -I DIABDAT.MPQ -I hellfire.mpq -I hfmonk.mpq -I hfmusic.mpq -I hfvoice.mpq '/sdcard/Download/setup_diablo_1.09_hellfire_v2_(30038).exe'
mv hellfire/h*.mpq ./
rmdir hellfire
```

Locate the app icon for DevilutionX and long press to access additional options  
Select the `Import Data` option from the list  
![Screenshot_20221029-104244](https://user-images.githubusercontent.com/9203145/198837841-077af944-9e9c-4620-b25d-e391ffe798b1.png)  

In the file browser that appears, navigate to the DevilutionX directory and use the `Select All` option to import all the MPQ files at once  
This may take a few seconds, the file browser will close automatically when the import complete  
Open DevilutionX to start playing  

_Note: The import process copies the MPQ files into internal storage for the DevilutionX app.
       Once you have verified that the app is working, feel free to delete the DevilutionX directory to free up space._  

# iOS

Open DevilutionX then close it  

Login to GOG.com and download the [Diablo_Setup.exe](https://www.gog.com/downloads/diablo/en1installer0)  

Download and Open [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243)  
Install innoextract  
`apk add innoextract`  

Open the iOS Files app  
Go to your Downloads folder
Copy or Move setup_diablo_1.09_hellfire_v2_(30038).exe to iSH > root

Go back to iSH  
Extract the MPQs  
`innoextract -I DIABDAT.MPQ -I hellfire.mpq -I hfmonk.mpq -I hfmusic.mpq -I hfvoice.mpq 'setup_diablo_1.09_hellfire_v2_(30038).exe' && mv hellfire/h*.mpq ./ && rmdir hellfire`

Go back to Files  
Copy or Move all MPQs to On My iPhone > DevilutionX

Open DevilutionX