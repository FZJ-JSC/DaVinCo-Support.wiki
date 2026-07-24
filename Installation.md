# Installation
This page covers all the required steps to install and set up DaVinCo on your machine.

DaVinCo currently supports both Windows and Linux (64-bit) systems. The actual performance requirements of DaVinCo heavily depend on the data you visualize. This is further restricted when using VR/XR goggles, which usually require advanced hardware to utilize properly.

#### Recommended Hardware:
- 8GB RAM
- Dedicated Graphics Card
- Broadband Internet connection
- ~3GB of free disk space

## Steam
DaVinCo is distributed in binary form using the digital distribution platform [Steam](https://store.steampowered.com). To install and use DaVinCo, you must have it installed on your machine and own a Steam Account:

1) Create your Steam account [here](https://store.steampowered.com/join/)
2) Download the Steam installer [here](https://store.steampowered.com/about/) and follow its instructions to install Steam on your machine.
3) Open Steam and log in with your account.

## Installing DaVinCo
Once you have Steam up and running, installing DaVinCo can be done in a few clicks:

<img align="right" src="https://github.com/user-attachments/assets/569b3470-1713-46c3-b9fc-7ba9ca8812b6" />

1) Go to the Store Page in your Steam Client and search for *DaVinCo*.
2) Click the big green button to add DaVinCo to your account's library and start the installation.
3) In the pop-up, you can select where DaVinCo will be installed. The default is `C:/Program Files (x86)/Steam/steamapps/common/DaVinCo/`on Windows and `~/.local/share/Steam/steamapps/common/DaVinCo/` on Linux.
3) Clicking the `Manage Downloads` button at the bottom will open your library, where the download progress can be seen.

### Betas and Nightly Branch
To get access to new features currently in development, DaVinCo provides a `nightly` branch. It always contains the newest code changes and is automatically updated when new features are added. This can be useful for developers to test new features or for users who need access to a feature that is not mature enough to be included in the main application.

> [!WARNING]
> The nightly DaVinCo version might contain experimental features or bugs.

1) Open your Steam Client and navigate to your Library.
2) Find DaVinCo in the sidebar on the left, then right-click and go to *Properties*.
3) Navigate to *Game Versions & Betas* and select *nightly* in the radio menu.

## Set up your VR/XR device
To use DaVinCo with your VR/XR device, you need to be able to stream games from your machine to your goggles. This is often done via a USB or mutual WiFi connection, but the exact setup depends on the vendor and model of the VR/CR device.
One common step in most of these procedures is using **SteamVR**. SteamVR is a VR runtime distributed by Steam that is compatible with almost all VR/XR devices. It connects to a VR application running on your machine on one side and to the HMD on the other, allowing data to stream between them. 

<img align="right" src="https://github.com/user-attachments/assets/0d82b1de-a5ea-4abd-a4bf-4fe20a7c0209" />

SteamVR can be easily installed by using the Steam Store. After the installation has finished (and any potential vendor-specific installation steps have been followed), it can be started in the Steam Library. After you start SteamVR, you should see your HMD (and connected controllers or base stations) as small green-blue icons.

If your VR/XR device shows up in SteamVR, that usually indicates that you can work with it in DaVinCo.

## Next step
After DaVinCo is installed and running on your machine, please continue to the [Beginner's Walkthrough](./Beginner's-Walkthrough).