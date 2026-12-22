<p align="center">
  <img src="assets/banner.png" alt="Clyde: keep your Discord token safe from grabbers" width="720">
</p>

<p align="center">
  <a href="https://github.com/kawat7622-collab/Clyde/releases/latest/download/Clyde-Installer.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-D97757?style=for-the-badge" alt="Download Clyde for Windows"></a>
  <a href="https://clyde-3.gitbook.io/clyde-docs/"><img src="https://img.shields.io/badge/Read%20the%20docs-3F3E3A?style=for-the-badge" alt="Read Clyde's docs"></a>
</p>

<p align="center">For Windows 10 and 11 (64-bit)</p>

Clyde is a small Windows app that guards your **Discord token**, the key Discord keeps on your PC so you stay logged in. Token grabbers steal it so someone else can use your account. Clyde watches every place the token is kept, holds the token files while no other program has them open so a grabber waits until Clyde has checked it, and closes a grabber before it gets the file, or right after it opened one Clyde couldn't hold. From the moment Windows starts, and without a driver.

Everything happens on your PC. Clyde never reads your token, and it goes online only to check for updates of itself and of its threat database, and to VirusTotal only if you turn that on.

<p align="center">
  <img src="assets/activity.png" alt="Clyde's Activity page, after it closed a Python grabber" width="720">
</p>

## Features

- **Stops grabbers at the file.** While no other program has a token file open, Clyde holds it with a part of Windows any program may use. A program that opens it waits until Clyde has checked who it is, and a grabber is closed while it waits, before it has your token. Discord and your browsers get their files, and nothing waits for more than 3 seconds.
- **Closes grabbers fast.** When Discord or your browser has a token file open, Clyde can't hold it without making Discord hang. Windows tells Clyde about every file open, so it closes a grabber within a fraction of a second, usually in less than a tenth. A very fast one can still read the token first: see [Good to know](#good-to-know).
- **Protects from the moment Windows starts.** Clyde Protection, a small Windows service, does the work, also when Clyde's window is closed, before you sign in, and for everyone who uses the PC. If it crashes, Windows starts it again within seconds.
- **Guards every place your token is kept**, in every profile: the Discord apps (Discord, PTB, Canary and Development), Discord's own code, Vesktop and other Discord apps, Chrome, Edge, Brave and other Chromium browsers, Opera and Opera GX, and Firefox and browsers built on it.
- **Leaves Discord and your browser alone.** A program may always open its own files, as long as it is signed by its maker. A copy of Discord outside Discord's own folder doesn't count.
- **Catches scripts.** When Python, Node.js, PowerShell or another script runner opens your token, Clyde finds the script behind it, for example `Grabber.py`, and closes it together with the window that started it.
- **Shows you who it was.** The activity log lists every program that opened your token, with its file, publisher and what started it.
- **Says only what it knows.** A line says **Closed** once Windows confirms that the program is closed, and shows how long it took and why Clyde closed it. Closed doesn't mean that nothing was read, and Clyde says so. If the program closed by itself first, or Clyde couldn't close it, the line says that.
- **Keeps what really happened.** A line in the log never changes afterwards. Next to it you see whether the program is allowed now.
- **A timeline of Clyde itself.** Next to the log, the **Timeline** shows when protection was turned on or off, when the state changed, when the self-test passed, when Windows or Clyde was updated, and every change to your allowed programs, for 90 days.
- **Checks itself.** The top of the window says in one line how well you are protected (**Protection active**, **Protection degraded**, **Protection disabled** or **Critical error**). Clyde also checks its own program files. Clyde tests its own protection, also after the PC wakes up and after a Windows update. The **Statistics** page says first whether Clyde protects you, and lists only what needs your attention, with what to do. **Technical details** there shows each part of Clyde in a word, and a line that says what protects your token files right now: held before a program gets them (**Preventive**), closed right after (**Reactive**), only partly for a while, or not at all, with how many files Clyde holds. No made-up percentage.
- **Shows what it has done.** The **Statistics** page shows how many suspicious programs opened your token, how many Clyde stopped before they got it, and how many may have read it, what Clyde did with each, and what to do. **Technical details** has a chart of every response time with the average, median, P95 and P99, and how Clyde's monitoring went. For the last 24 hours, 7 days, 30 days or all time. Days begin at midnight on your PC's clock, and the page says where the period begins.
- **Notices tampering.** Clyde seals the settings that decide about programs. When something else changes or damages them, Clyde uses its copy, puts them back and tells you.
- **Keeps what it saved, or tells you.** When Windows doesn't let Clyde save its timeline or statistics, it tries again every minute, and after three failures in a row **Health** says so. It never writes over what it saved before. **Clear log** deletes everything or nothing, and says which.
- **Scans files before you open them.** The **File Scanner** checks a file you drop on it, choose, or pick with **Scan with Clyde** in File Explorer, for Discord token grabbers and other malware: with Clyde's own rules, Microsoft Defender, Windows' check of its signature, Clyde's threat database, and VirusTotal by its SHA-256 if you add your own key. It never opens or runs the file, and reads it in an isolated reader. It reads archives and installers inside, explains everything it finds, keeps a history, and can put a file in an encrypted quarantine. **Download Protection** can scan your finished downloads. Clyde never says a file is safe: the best it says is that no known threats were detected.
- **Lets you decide.** Allow a program you trust, block it again, or delete a grabber for good. What you allow is the file itself, so another file in its place is closed.
- **Tells you right away** with a small pop-up in the corner of your screen: which program, and what Clyde did. **See details** opens its line in the log, with the file, who made it, what started it and why Clyde reacted.
- **Stays out of the way.** The service uses next to no CPU and about 13 MB of memory when nothing happens in our tests, and at most 50 MB while every processor opened files at once. Clyde's window, with the bunny next to the clock and the pop-ups, starts when you sign in.
- **Updates with one click, or by itself.** Click **Check now** to get the newest version, or let Clyde install new versions by itself. It checks that each one is signed by its maker first.
- **Help is one click away.** **Help & docs** in Clyde opens the [Clyde docs](https://clyde-3.gitbook.io/clyde-docs/) in your browser. If someone helps you, **Export report** in **Settings** saves a text file that says how each part of Clyde is doing, without program names, the log, your name, your folders or your PC's name. **Save report** next to it makes a security report for yourself, a page with everything: the state, the numbers, the timeline, your allowed programs and the latest lines of the log.

## Install

1. Download **[Clyde-Installer.exe](https://github.com/kawat7622-collab/Clyde/releases/latest/download/Clyde-Installer.exe)**. The link always gives the newest version.
2. Open it and choose **Yes** when Windows asks if it may make changes to your device.
3. Choose **Install**, and then **Open Clyde**.

<p align="center">
  <img src="assets/installer.png" alt="The Clyde installer" width="540">
</p>

The installer puts Clyde in `C:\Program Files\Clyde`, installs the **Clyde Protection** service, adds a shortcut to the desktop and the Start menu, adds Clyde to **Settings > Apps**, and starts it. Clyde needs the free [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft. If your PC doesn't have it, the installer downloads it from Microsoft (about 60 MB), checks Microsoft's signature and installs it for you.

> [!NOTE]
> The installer isn't signed with a code signing certificate yet, so Windows SmartScreen may say **Windows protected your PC**. Choose **More info** and then **Run anyway**, but only if you downloaded Clyde from this page.

**Update:** open **Settings > Updates** in Clyde and click **Check now**. Or turn on **Update Clyde automatically** there, which is off by default: Clyde then checks [its releases](https://github.com/kawat7622-collab/Clyde/releases) a minute after it starts and every 3 minutes after that, and installs a new version right away. You can also open a newer installer. Your settings, allowed programs and statistics stay.

**Uninstall:** open **Settings > Apps > Installed apps** in Windows, find **Clyde** and choose **Uninstall**. The service goes too. Tick **Also delete my settings, allowed programs and statistics** if you want those gone too.

**Going back to 1.5.2:** uninstall Clyde first, and then install 1.5.2. An installer of 1.5.2 doesn't know about the service.

## How Clyde decides

| | Who | What Clyde does |
| --- | --- | --- |
| **Left alone** | The owner of the files, such as Discord opening Discord's files, and Windows itself | Nothing |
| **Allowed** | Programs you allowed, as long as the file hasn't changed. A signed program may update itself, as long as the same maker signed it | Leaves them alone and logs them |
| **Closed** | Every other program, including unknown programs, scripts and command tools such as PowerShell and curl | Closes it and everything it started |
| **Detected** | Apps installed in Program Files where only an administrator can change them, programs that may be the real Discord or browser when Clyde can't be sure, a program with Discord's name in Discord's folder that isn't signed by Discord, and signed programs that only asked for a file's size or date | Logs them but doesn't close them, so Clyde never breaks an installed app |

## Privacy

- **Clyde goes online only to check for updates**, and only when you click **Check now** or turn on automatic updates. It downloads a small file from this page's releases, and the new installer when there is one. The File Scanner looks for a newer threat database here once a day, unless you turn that off, and asks VirusTotal about a file's SHA-256 only when you turned that on with your own key. It never uploads a file. Clyde sends nothing about you: GitHub only sees an ordinary download from your internet address. No account, no cloud, no telemetry and no ads.
- **Updates are signed.** Each release comes with a file signed with Clyde's release key, which only Clyde's maker has. Clyde runs a new installer only if it matches that file exactly, so a changed download, or a release someone else put here, is never run.
- **Help & docs** only opens the docs in your browser.
- **Clyde never reads your token.** It only notices which program opens the files your token is kept in.
- **Clyde doesn't read the memory of other programs.** It gets what it needs from Windows: the name of each file a program opens, and how the program was started.
- **The activity log lives in memory only.** It is gone when your PC restarts or Clyde updates. Clyde keeps only how many programs there were and in which hour or day, for the **Statistics** page, and not which ones.
- **Clyde saves only your settings, the programs you allowed, the timeline and the numbers on the Statistics page**, in the Windows registry under `HKEY_LOCAL_MACHINE\SOFTWARE\Clyde`. Only administrators can open it, so a grabber without administrator rights can't allow itself or turn Clyde off.
- **The timeline names only programs you allowed**, never one that Clyde closed or logged. It keeps at most 300 lines for 90 days, and **Clear log** deletes it.
- **The reports are made only when you click Export report or Save report**, and saved where you choose. Clyde never sends them anywhere. The security report has the names and folders of programs, so think before you share it; the diagnostic report has none.
- **Windows' Event Viewer** gets a short line when Clyde's protection starts, stops or repairs itself. It never names the programs that opened your token.

The installer goes online only to download .NET from Microsoft, and only when your PC doesn't have it.

## How Clyde protects

Windows only tells administrators about file opens as they happen, so the **Clyde Protection** service runs as the system, with all special rights taken away except the two it needs: to look at and close programs. It uses **Event Tracing for Windows**, which is built into Windows: it gets a short notice for each file open and program start, checks it in memory and drops it right away, unless a program opened one of your token files. Only Clyde's own window can talk to the service. Clyde doesn't change Windows settings.

If Windows can't give Clyde these notices, Clyde checks every few seconds instead, and its window says **Protection degraded**. If the service can't run, Clyde's window protects you by itself and says so.

**The access gate.** Clyde holds each token file that no other program has open with an opportunistic lock, which Windows offers every program. When another program opens the file, Windows makes it wait and tells Clyde who it is. Clyde lets Discord, your browsers, Windows itself and the programs you allowed through, and closes a program it doesn't trust while it still waits. After a program is done with the file, Clyde holds it again within milliseconds. A program never waits more than 3 seconds, so Discord never hangs on Clyde. Clyde has no driver, needs none, and never turns a Windows protection off.

## Good to know

Clyde is a strong extra layer, not an antivirus.

- While Discord or your browser has a token file open, Clyde can't hold it, and reacts right after the file is opened. A very fast grabber may read your token before Clyde closes it. In our tests of 2.3.0 on one PC, Clyde closed every test program 16 to 36 ms after it read the file, and those that sent what they read within that time got it out first: 6 of 20. Keep **two-factor authentication** on in Discord.
- It can't hold back a grabber with administrator rights: such a program can stop the service. Keep **User Account Control** on in Windows, so it asks before a program gets them. Clyde tells you on its **Statistics** page when it is off.
- It guards the token on your disk. It doesn't stop fake login pages, QR code login scams, or plugins and scripts that run inside Discord or your browser.
- Its File Scanner checks files you give it; it doesn't watch your whole PC or remove malware by itself. Keep Windows Security or another antivirus on.

If Clyde blocked a grabber, change your Discord password, delete the grabber with **Delete file**, and run a full scan with your antivirus.

## Help

Read the **[Clyde docs](https://clyde-3.gitbook.io/clyde-docs/)**, or click **Help & docs** at the bottom of Clyde's sidebar.
