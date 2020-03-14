**Work in Progress!**

# Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)

# Introduction

This page will guide you though the setup of the Rigs of Rods multiplayer bot. 
This tutorial assumes you have a RoRNet 2.42 server already setup and running. If not, see the [Multiplayer server setup page](https://docs.rigsofrods.org/gameplay/multiplayer-server-setup/).

# Prerequisites

- RoRNet 2.42 multiplayer server 
- Python 2.7.3 - 2.7.17
- IRC server (highly recommended, but optional)
- A brain, some basic computer knowledge, and some patience

# IRC server 

To provide server output and control, the bot connects to an IRC server. We highly recommend you create your own private IRC server using [InspIRCd](http://www.inspircd.org/) or [UnrealIRCd](https://www.unrealircd.org/). But you can use a public IRC server instead, such as Freenode.

If you find setting up your own IRC server to be too difficult or you simply only care about the in-game features, you have the option to disable IRC support. 
However, this will greatly limit the bot's functionality:

- No server output/control outside of RoR 
- Only in-game commands can be used 
- If the event of a server crash, you will have to kill and restart the bot, rather than just typing `!connect` in IRC

This will be discussed further in the configuration section. 

# Windows installation

## Installing Python

First, Download the latest version of Python 2.7 (2.7.17) for your OS type (64-bit or 32-bit):

[64-bit](https://www.python.org/ftp/python/2.7.17/python-2.7.17.amd64.msi)

[32-bit](https://www.python.org/ftp/python/2.7.17/python-2.7.17.msi)

Once downloaded, double-click to run the setup.

The setup will first ask you to install for just you or all users. Leave the default selected and click Next.

![Python1](https://i.imgur.com/OQEemux.png)

By default, Python will be installed to `C:\Python27`. It is recommended to install to the default directory as it'll save you from doing an extra step later.
Click Next.

![Python2](https://i.imgur.com/aWmoCxt.png)

Leave the default options selected and click Next.

![Python3](https://i.imgur.com/vJUT8sS.png)

The installation of Python will begin. Once finished, click Next and restart your PC when prompted.

![Python4](https://i.imgur.com/mG9gdSb.png)

![Python5](https://i.imgur.com/gEdLFyX.png)

Python has been installed. 

# Downloading the bot 

Download the latest version of the bot from the [Releases](https://github.com/CuriousMike56/RoRServerBot/releases) page. 






