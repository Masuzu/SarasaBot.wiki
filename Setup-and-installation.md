[Prerequisites](https://github.com/Masuzu/SarasaBot/wiki/Setup-and-installation#prerequisites)

[Installation](https://github.com/Masuzu/SarasaBot/wiki/Setup-and-installation#installation)

[Getting down to business: first run](https://github.com/Masuzu/SarasaBot/wiki/Getting-started)

# Prerequisites

- A Twitter *developer account* (any Twitter account will do, it does not need to be tied to your Granblue Fantasy account). Please refer to this [post](https://github.com/Masuzu/SarasaBot/issues/199) for more details about requesting a Twitter developer account. However, note that you do not need a Twitter *development account* to use the [Train Mode](https://github.com/Masuzu/SarasaBot/wiki/Train-Mode).
- Chrome browser version of the game: http://game.granbluefantasy.jp
- Chomium v67.0.3366.0 or a more recent version. Please note that some Chrome versions are [not compatible](https://github.com/Masuzu/ZooeyBot/issues/625). You can download specific Chromium versions [here](https://chromium.woolyss.com/download/). Some older versions may also be compatible. Version 67.0.3366.0 is guaranteed to be compatible.
- Download and install [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145). Make sure to download the 32-bit version (`vc_redist.x86.exe`).
- Make sure to set your browser zoom to 100% and your Windows scaling to 100% as well ([Windows 7](https://imgur.com/OrxMvL0), [Windows 10](http://www.pcworld.com/article/2953978/displays/use-windows-10s-individual-display-scaling-to-perfect-your-multi-monitor-setup.html)).
- A screen resolution with a height greater than 800 pixels is highly recommended to avoid having some buttons in the footer menu (such as "My Page") overlapping other buttons.
- Use _Medium Window size_ for your in-game settings, which can be configured on [this page](http://game.granbluefantasy.jp/#setting/pc)

After making sure that you satisfied the prerequisites, you will need to register a new account on the [download website](https://gbtools.azurewebsites.net/SarasaBot/en/Home). This will grant you access to the [Sarasa Bot management page](https://gbtools.azurewebsites.net/SarasaBot/en/Manage), where you can get a new licence as well as the download link. Use the serial number generator provided on that same page (direct download [here](https://gbtools.azurewebsites.net/en/Account/GBFPokerBotSerialNumberGenerator)) to obtain a serial number for your computer.

Download the _Sarasa Bot ZIP archive_ from the [Sarasa Bot management page](https://gbtools.azurewebsites.net/SarasaBot/en/Manage), **extract** the downloaded file and proceed as described below.


# Installation

## Installing the SarasaBot Chrome Extension

Navigate to [chrome://extensions/](chrome://extensions/) in your Chrome browser, then tick the _Developer mode_ checkbox:
![](https://i.imgur.com/0OKAWuq.png)

Then click on the _Load unpacked extension_ button and select the folder `sarasa-bot-extension`.

For people worried about the use of Chrome extensions, please [read this](https://github.com/Masuzu/ZooeyBot/wiki/FAQ#why-viramate-or-insert-here-any-other-extension-name-which-can-be-found-on-the-chrome-store-can-be-easily-detected).

## Obtaining Twitter credentials for Sarasa Bot

Sarasa Bot uses these credentials to track raids in real time.

As of July 2018, a Twitter developer account is required to be able to continue with this step. Please refer to this [post](https://github.com/Masuzu/SarasaBot/issues/199) for more details about requesting a Twitter developer account. Once you obtain Twitter developer access, to get Twitter credentials for Sarasa Bot, log in your Twitter account and navigate to https://apps.twitter.com/app/new to create a new Twitter app. Your newly created Twitter app will appear on the dashboard at https://apps.twitter.com/
Select it and click on the `Keys and Access Tokens` tab. You should see something similar to this:
![](https://i.imgur.com/KZD8DxT.png)

Open the configuration file `SarasaBot.ini` and update the 4 parameters `ConsumerKey`, `ConsumerSecret`, `AccessToken` and `AccessTokenSecret` by copying the ones of your Twitter app. You only need to do it once, phew!

**Make sure that when you save the configuration file `SarasaBot.ini`, it is encoded as UTF8. Some text editors such as Sublime and Notepad++ let you select the file encoding:**
![](https://i.imgur.com/bO0O3nv.png)