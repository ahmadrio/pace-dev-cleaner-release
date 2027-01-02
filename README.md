# PACE Dev Cleaner

![PACE Dev Cleaner: free up disk space on your Mac](docs/images/social-preview.png)

[Bahasa Indonesia](README.id.md)

PACE Dev Cleaner frees up disk space on a developer's Mac: package manager caches, Xcode leftovers, Docker, and apps you no longer open. It shows what it found first, and deletes nothing until you confirm. It is free, in English and Bahasa Indonesia.

**[Download the latest version](https://github.com/ahmadrio/pace-dev-cleaner-release/releases/latest)** · macOS 26 or later, Apple Silicon

## What it does

- **Overview:** how full the disk is, one button that scans the quick things, and what you have freed so far.
- **Caches:** npm, Yarn, pnpm, Bun, Composer, pip, Go, Homebrew, CocoaPods, Gradle, Maven, Flutter, NuGet, Xcode, iOS Simulator, app caches, logs and the Trash.
- **Docker and OrbStack:** stop containers, remove the containers, images, volumes and build cache you pick, or clean everything unused at once.
- **Local servers:** the dev servers and databases that are running (Next.js, Vite, Laravel, Go and more), with their port, project, CPU and RAM. Tick the ones to stop.
- **Apps:** find the ones you rarely open, and uninstall an app together with its leftover files.
- **Updates:** Homebrew, apps from a DMG, apps with their own updater, and the App Store, in one list.
- **Largest folders:** where the space went, one click away from Finder.
- **RAM:** the memory pressure, and the heaviest apps, which you can quit.
- **Malware check:** signs of malware in AI skills, plugins, hooks and MCP servers, in apps, in VS Code, Cursor and browser extensions, in npm and pip install scripts, and in what starts by itself. Each finding gives the file, the line and the reason in plain words.

| Clean caches | Docker |
|---|---|
| ![Caches grouped into safe, heavy and permanent](docs/images/cache.png) | ![Docker containers to remove, with a summary per tab](docs/images/docker.png) |
| **Rarely used apps** | **Update apps** |
| ![Apps sorted by size, with when they were last opened](docs/images/apps.png) | ![Updates from Homebrew, DMG apps and the App Store](docs/images/updates.png) |

*The pictures use demo data.*

## Install

1. Download `PACE-Dev-Cleaner-<version>.zip` from [Releases](https://github.com/ahmadrio/pace-dev-cleaner-release/releases/latest), open it, and drag PACE Dev Cleaner to the Applications folder.
2. Open PACE Dev Cleaner. macOS will block it because Apple has not notarized this app. Close the message (don't choose *Move to Trash*).
3. Open System Settings, Privacy & Security. Scroll to Security, then click **Open Anyway** next to PACE Dev Cleaner.
4. Click **Open Anyway** again, and enter your Mac password if asked.

You only do steps 2 to 4 once. A guide with screenshots, in Indonesian: [www.ahmadrio.my.id/install-mac](https://www.ahmadrio.my.id/install-mac).

**Coming from Mac Cleaner?** This is the same app under a new name. Install PACE Dev Cleaner, then remove Mac Cleaner; the *Uninstall apps* screen can do that. macOS asks for the permissions once more.

## Safety

- **Nothing is deleted without a confirmation** that lists every item. The riskiest actions also ask you to type a word.
- **Dry run**, the switch at the top right, shows what would happen without deleting anything.
- Never touched: Desktop, Documents, Downloads, Pictures, Music, Movies, your projects, `~/.ssh` and Keychains.
- Uninstalled apps and their leftovers go to the **Trash**, so you can put them back.
- **Local servers** only lists your own servers that it recognises, never macOS, apps or Docker itself. Right before it stops one, it checks that it is still the same server. A server is asked to stop; it is only forced if you choose that.
- **Malware check** only reads: it runs nothing it finds. A skill or LaunchAgent goes to the Trash only when you choose that, and one button puts it back. Plugins and skills that another tool manages are left alone; you get that tool's own command to remove them. To recognise the apps you built yourself, it reads the certificates in your Keychain, not the keys.

Every cache has a kind:

| Kind | What happens after cleaning | Examples |
|---|---|---|
| **Safe** | Rebuilt by itself. Ticked after a scan | npm, Homebrew downloads, Xcode DerivedData, app caches |
| **Heavy** | Downloaded again on your next build | Gradle, Maven, Go modules, NuGet |
| **Permanent** | Gone for good | The Trash |

Untick a safe cache and it stays unticked in later scans. The folder button beside it shows what would be emptied.

**Docker volumes** can hold databases. They are only removed when you pick them, or choose *Remove everything unused* or a reset, and you type a word to confirm.

**The malware check is not an antivirus.** It knows published signs, such as a download that runs right away, a disguised command, text only an AI can read, or a program that borrows Apple's name. It can't see code that is downloaded later, harmful orders in ordinary sentences, or what is inside compiled programs. "No known signs" doesn't mean that a Mac is safe.

## Permissions

macOS asks for these when a feature needs one. Full Disk Access is yours to turn on; the welcome and **Help › Check Permissions** show whether it is.

| Permission | What for |
|---|---|
| Finder control (Automation) | Moving apps, leftover files and skills to the Trash, and emptying it |
| Full Disk Access (optional) | Measuring sandboxed apps' data in *Largest folders*, and the Trash |
| App Management | Replacing apps when you update them |
| Notifications (optional) | Telling you when something long has finished. Off until you turn it on in Settings |

## Shortcuts

| Shortcut | Action |
|---|---|
| ⌘1 to ⌘9, ⌘0 | Switch screens |
| ⌘R | Scan the current screen again |
| ⌘, | Settings: language, updates, notifications |

The **Help** menu has the full list of shortcuts and a short tour of the main buttons.

## Updates

PACE Dev Cleaner checks for a new version when it opens and once a day after that. It installs one while you use another app, when nothing is running or ticked, and only if it is signed with the same certificate as the one you have. The old version goes to the Trash. You can turn this off in Settings, or look by hand with **PACE Dev Cleaner › Check for Updates…**.

## Privacy

- PACE Dev Cleaner sends no usage data. The cleaning history (a date, a kind and a size) stays on your Mac.
- The malware check works on your Mac alone. No files, names or fingerprints are sent anywhere, and what it shows has passwords and keys masked.
- It goes online to check for its own updates on GitHub, and when you check your apps for updates: Homebrew, the apps' own update feeds and the App Store.

## If something goes wrong

Messages about a failure end with a number such as `PDC-4002`. [docs/KODE-ERROR.md](docs/KODE-ERROR.md) (in Indonesian) says what each one means and what to do. Please mention it when you [open an issue](https://github.com/ahmadrio/pace-dev-cleaner-release/issues).

- **Free space didn't go up right away.** macOS may hold deleted space in local snapshots. Look again after a few minutes.
- **An app shows "never recorded".** macOS has no record of it being opened: it never was, or only from the Terminal.
- **RAM looks full.** macOS fills free RAM with cache on purpose. What slows a Mac down is the memory pressure, so that is what the app shows.

## Support

PACE Dev Cleaner is free. If it helps you, you can support its development through [Saweria](https://saweria.co/pacedev) (Indonesia) or [Ko-fi](https://ko-fi.com/pacedev) (international). Donations are optional and do not unlock extra features.

## License

PACE Dev Cleaner is free to use and share, for personal and commercial work. See [LICENSE](LICENSE).
