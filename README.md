<p align="center">
  <img src="assets/banner.png" alt="Clyde: keep your Discord token safe from grabbers" width="720">
</p>

<p align="center">
  <a href="https://github.com/kawat7622-collab/Clyde/releases/latest/download/Clyde-Installer.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-D97757?style=for-the-badge" alt="Download Clyde for Windows"></a>
  <a href="https://clyde-3.gitbook.io/clyde-docs/"><img src="https://img.shields.io/badge/Read%20the%20docs-3F3E3A?style=for-the-badge" alt="Read Clyde's docs"></a>
</p>

<p align="center">For Windows 10 and 11 (64-bit)</p>

Clyde is a small Windows app that guards your **Discord token**, the key Discord keeps on your PC so you stay logged in. Token grabbers steal it so someone else can use your account. Clyde watches every place the token is kept and closes a grabber right after it opens it.

Everything happens on your PC. Clyde never reads your token, and it goes online only to check for updates.

<p align="center">
  <img src="assets/activity.png" alt="Clyde's Activity page, after it closed a Python grabber" width="720">
</p>

## Features

- **Closes grabbers fast.** Windows tells Clyde about every file open, so it closes a grabber within a fraction of a second, usually in less than a tenth. A very fast one can still read the token first: see [Good to know](#good-to-know).
- **Guards every place your token is kept**, in every profile: the Discord apps (Discord, PTB, Canary and Development), Discord's own code, Vesktop and other Discord apps, Chrome, Edge, Brave and other Chromium browsers, Opera and Opera GX, and Firefox and browsers built on it.
- **Leaves Discord and your browser alone.** A program may always open its own files, as long as it is signed by its maker. A copy of Discord outside Discord's own folder doesn't count.
- **Catches scripts.** When Python, Node.js, PowerShell or another script runner opens your token, Clyde finds the script behind it, for example `Grabber.py`, and closes it together with the window that started it.
- **Shows you who it was.** The activity log lists every program that opened your token, with its file, publisher and what started it.
- **Says only what it knows.** A line says **Blocked** once Windows confirms that the program is closed, and shows how long it took. If the program closed by itself first, or Clyde couldn't close it, the line says that.
- **Keeps what really happened.** A line in the log never changes afterwards. Next to it you see whether the program is allowed now.
- **Checks itself.** The **Statistics** page shows whether every part of Clyde works, how many programs opened your token and how fast Clyde closed them. If something keeps Clyde from protecting you, it says so.
- **Lets you decide.** Allow a program you trust, block it again, or delete a grabber for good. What you allow is the file itself, so another file in its place is closed.
- **Tells you right away** with a small pop-up in the corner of your screen.
- **Stays out of the way.** Clyde starts with Windows, keeps protecting you from next to the clock, and uses next to no CPU and only a few MB of memory while its window is closed.
- **Updates with one click, or by itself.** Click **Check now** to get the newest version, or let Clyde install new versions by itself. It checks that each one is signed by its maker first.
- **Help is one click away.** **Help & docs** in Clyde opens the [Clyde docs](https://clyde-3.gitbook.io/clyde-docs/) in your browser.

## Install

1. Download **[Clyde-Installer.exe](https://github.com/kawat7622-collab/Clyde/releases/latest/download/Clyde-Installer.exe)**. The link always gives the newest version.
2. Open it and choose **Yes** when Windows asks if it may make changes to your device.
3. Choose **Install**, and then **Open Clyde**.

<p align="center">
  <img src="assets/installer.png" alt="The Clyde installer" width="540">
</p>

The installer puts Clyde in `C:\Program Files\Clyde`, adds a shortcut to the desktop and the Start menu, adds Clyde to **Settings > Apps**, and starts it. Clyde needs the free [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft. If your PC doesn't have it, the installer downloads it from Microsoft (about 60 MB), checks Microsoft's signature and installs it for you.

> [!NOTE]
> The installer isn't signed with a code signing certificate yet, so Windows SmartScreen may say **Windows protected your PC**. Choose **More info** and then **Run anyway**, but only if you downloaded Clyde from this page.

**Update:** open **Settings > Updates** in Clyde and click **Check now**. Or turn on **Update Clyde automatically** there, which is off by default: Clyde then checks [its releases](https://github.com/kawat7622-collab/Clyde/releases) a minute after it starts and every 3 minutes after that, and installs a new version right away. You can also open a newer installer. Your settings, allowed programs and statistics stay.

**Uninstall:** open **Settings > Apps > Installed apps** in Windows, find **Clyde** and choose **Uninstall**. Tick **Also delete my settings, allowed programs and statistics** if you want those gone too.

## How Clyde decides

| | Who | What Clyde does |
| --- | --- | --- |
| **Left alone** | The owner of the files, such as Discord opening Discord's files, and Windows itself | Nothing |
| **Allowed** | Programs you allowed, as long as the file hasn't changed. A signed program may update itself, as long as the same maker signed it | Leaves them alone and logs them |
| **Blocked** | Every other program, including unknown programs, scripts and command tools such as PowerShell and curl | Closes it and everything it started |
| **Detected** | Apps installed in Program Files, and programs that may be the real Discord or browser, when Clyde can't be sure | Logs them but doesn't close them, so Clyde never breaks an installed app |

## Privacy

- **Clyde goes online only to check for updates**, and only when you click **Check now** or turn on automatic updates. It downloads a small file from this page's releases, and the new installer when there is one. It sends nothing about you: GitHub only sees an ordinary download from your internet address. No account, no cloud, no telemetry and no ads.
- **Updates are signed.** Each release comes with a file signed with Clyde's release key, which only Clyde's maker has. Clyde runs a new installer only if it matches that file exactly, so a changed download, or a release someone else put here, is never run.
- **Help & docs** only opens the docs in your browser.
- **Clyde never reads your token.** It only notices which program opens the files your token is kept in.
- **Clyde doesn't read the memory of other programs.** It gets what it needs from Windows: the name of each file a program opens, and how the program was started.
- **The activity log lives in memory only.** It is gone when Clyde quits or your PC restarts. Clyde keeps only how many programs there were, for the **Statistics** page, and not which ones.
- **Clyde saves only your settings, the programs you allowed and the numbers on the Statistics page**, in the Windows registry under `HKEY_LOCAL_MACHINE\SOFTWARE\Clyde`. Only administrators can open it, so a grabber without administrator rights can't allow itself or turn Clyde off.

The installer goes online only to download .NET from Microsoft, and only when your PC doesn't have it.

## Why administrator?

Windows only tells administrators about file opens as they happen. Clyde uses **Event Tracing for Windows**, which is built into Windows: it gets a short notice for each file open and program start, checks it in memory and drops it right away, unless a program opened one of your token files. Clyde installs no drivers or services and doesn't change Windows settings.

If Windows can't give Clyde these notices, Clyde checks every few seconds instead, and its window says **Limited**.

## Good to know

Clyde is a strong extra layer, not an antivirus.

- It reacts right after a file is opened, so a very fast grabber may read your token before Clyde closes it. Keep **two-factor authentication** on in Discord.
- It can't hold back a grabber with administrator rights. Keep **User Account Control** on in Windows, so it asks before a program gets them. Clyde tells you on its **Statistics** page when it is off.
- It guards the token on your disk. It doesn't stop fake login pages, QR code login scams, or plugins and scripts that run inside Discord or your browser.
- It doesn't scan for or remove malware. Keep Windows Security or another antivirus on.

If Clyde blocked a grabber, change your Discord password, delete the grabber with **Delete file**, and run a full scan with your antivirus.

## Help

Read the **[Clyde docs](https://clyde-3.gitbook.io/clyde-docs/)**, or click **Help & docs** at the bottom of Clyde's sidebar.
