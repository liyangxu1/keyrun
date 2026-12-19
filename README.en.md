<p align="right">
  <a href="./README.md">简体中文</a> | English
</p>

# KeyRun User Guide

This project is intended only to support students and researchers during the learning stage for study, research, and testing. Once you have the ability and proper conditions, please purchase and use an official JetBrains license to support high-quality tools and the broader software ecosystem.

JetBrains official website: [https://www.jetbrains.com/](https://www.jetbrains.com/)

The Typora material is intended to support students and researchers in learning, research, and testing. Please follow Typora's software license terms and purchase an official Typora license when you are able to support its continued development.

Typora official website: [https://typora.io/](https://typora.io/)

I built KeyRun so you can spend less time setting up tools and more time writing code. Whether you're studying computer science or teaching yourself to code, you can use KeyRun to explore how software is configured and activated on your own computer. Choose your operating system, run one command, and follow the prompts. There are no ads, and you don't need to follow any social media accounts.

Use now: [liyangxu1.github.io/keyrun/](https://liyangxu1.github.io/keyrun/)

If you are learning to code, join QQ group `920344087` to ask questions and discuss programming.

This tool is only for learning, research, and testing purposes. It must not be used for commercial scenarios, to bypass official software licensing, or for any purpose that violates software license agreements, platform rules, or local laws and regulations. For commercial use, please purchase an official JetBrains license.

## What It Does

- Provides operation entries for Windows, macOS, and Linux.
- Helps handle related startup configuration for locally installed JetBrains IDEs.
- Writes corresponding local configuration files for supported JetBrains products.
- Cleans up some historical configuration leftovers to reduce their impact on the current test environment.
- Provides a product list and quick search to confirm the currently covered product range.

Before running it, please understand that this tool modifies JetBrains IDE configuration under your local user directory. It is recommended to use it only in a virtual machine, test account, or rollback-ready environment.

## How To Use

1. Open the KeyRun page.
2. Close any running JetBrains IDE.
3. Choose the command for your operating system:
   - Windows: run it in an administrator PowerShell window.
   - macOS: run it in Terminal.
   - Linux: run it in Terminal.
4. Copy and run the command shown on the page.
5. Continue according to the script prompts.
6. Reopen your JetBrains IDE after the process is complete.

## Supported Products

- **JetBrains IDEs**: IntelliJ IDEA, PyCharm, GoLand, WebStorm, CLion, PhpStorm, Rider, DataGrip, RubyMine, RustRover, DataSpell, and AppCode. Compatibility varies by version.
- **Typora**: A macOS tool is available. The Windows and Linux tools are still experimental.
- **Navicat**: Coming soon. Stay tuned!

## Feedback and Contributions

If KeyRun has saved you time, share it with a friend who's learning to code, or give the repository a **Star**. Knowing it's useful to you is what keeps me working on it.

Is there an app you'd like KeyRun to support? [Open an issue](https://github.com/liyangxu1/keyrun/issues) with the app's name, version, and your operating system, or reach me in QQ group `920344087`. If you've already added support, pull requests are welcome.

## Before Use

- Windows requires running PowerShell with administrator privileges.
- macOS and Linux require an available terminal environment.
- macOS / Linux usually require `curl` and `jq`.
- Close all JetBrains IDEs before running it to avoid locked configuration files.
- If you have used other similar tools before, you may need to clean up old configuration and restart your computer first.
- This tool may affect existing IDE startup configuration. Back up important configuration before use.

## Typora (macOS)

The standalone [shell tool](./scripts/typora.sh) was adapted from the [upstream mac.js](https://github.com/FlyAIBox/typora-activate-for-mac/blob/main/mac.js). It uses the Bash, Perl, and OpenSSL tools included with macOS. It does not require Node.js, npm, Python, or Homebrew and does not install any dependencies. Run it separately from the JetBrains scripts.

Save your documents and quit Typora before running this command in Terminal. The script runs only if the download succeeds. It reads the machine code and email address directly from the terminal.

```bash
(script=$(mktemp -t keyrun-typora) && trap 'rm -f "$script"' EXIT && curl -fL --retry 2 https://raw.githubusercontent.com/liyangxu1/keyrun/main/scripts/typora.sh -o "$script" && /bin/bash "$script")
```

You can also download the script first, specify a custom app location, or restore a backup:

```bash
curl -fL --retry 2 https://raw.githubusercontent.com/liyangxu1/keyrun/main/scripts/typora.sh -o typora.sh
bash typora.sh --app "$HOME/Applications/Typora.app"
bash typora.sh --app "$HOME/Applications/Typora.app" --restore
```

- The default path is `/Applications/Typora.app`. Do not use `sudo`. The app and its parent directory must be writable by the current user.
- The script replaces the public key and verification server address in the binary, generates an offline token with a temporary private key, and re-signs the app.
- Before making changes, the script backs up the entire app to `Typora.app.keyrun-backup` in the same directory. If writing or signing fails, it attempts to restore the app and keeps the backup. It refuses to apply changes again while a backup exists.
- The script displays the token in Terminal and attempts to copy it to the clipboard. Paste it into Typora's offline activation screen. The temporary private key, machine code, and email address are cleaned up when the script exits and are not stored in a persistent cache.
- Only versions that contain the original upstream public key are supported. Compatibility after an update is not guaranteed. If the key is missing, the script exits without modifying the app.
- `--restore` restores the backed-up app files and leaves license preferences intact. Do not overwrite an upgraded installation with a backup from an older version.
- Tests with temporary files verified byte lengths, replacement of multiple public keys, signing with Chinese text, and invalid inputs. Activation was not verified against a real Typora installation.

## Typora (Windows and Linux)

The experimental Windows and Linux tool is an independent implementation informed by [Hapora](https://github.com/wpy030414/hapora). It is distributed as a prebuilt executable and requires no Node.js, pnpm, or Go installation. GitHub Actions publishes the builds to one [Typora Release](https://github.com/liyangxu1/keyrun/releases/tag/typora-desktop), and the launcher selects the file for your system and architecture. The commands below become available after the first successful release.

Save your documents and quit Typora. On Windows, run this in PowerShell:

```powershell
& ([scriptblock]::Create((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/liyangxu1/keyrun/main/scripts/typora-windows.ps1').Content))
```

On Linux, run this in a Bash terminal:

```bash
(script=$(mktemp) && trap 'rm -f "$script"' EXIT && curl -fsSL https://raw.githubusercontent.com/liyangxu1/keyrun/main/scripts/typora-linux.sh -o "$script" && bash "$script")
```

- Testing targets stable builds from the [official Typora website](https://typora.io/). On Windows, use the official x64 or ARM64 installer. On Linux, use the official `.deb` package or [official APT repository](https://support.typora.io/Typora-on-Linux/). Install Typora directly from these sources without building it yourself.
- The experimental KeyRun tool provides amd64 and arm64 builds and requires a writable Typora installation directory. It does not support 32-bit Windows or read-only installations such as Snap and AppImage.
- If the installation directory is not writable on Windows, use an administrator PowerShell under the same account. On Linux, run as the desktop user. The tool uses `sudo` only for operations in the system installation directory.
- After downloading the launcher script, use `-Dir`, `-Status`, or `-Restore` on Windows. The Linux equivalents are `--dir`, `--status`, and `--restore`.
- The tool backs up the application archive and existing license record before writing. Never restore an old backup over an upgraded installation. Start Typora manually afterward to check the result. This experimental build has not been verified against a real Typora installation on Windows or Linux.

## License

This project is licensed under the [GNU General Public License v3.0](./LICENSE).

## Anti-996 Statement

This project opposes the 996 work schedule. Users must keep the license notice, comply with applicable labor and employment laws, and must not force employees to waive their labor rights.

## Disclaimer

This tool is only for learning, research, and testing. It does not provide any commercial licensing capability and must not be used commercially or to bypass official licensing. Any licensing, compliance, data, configuration, or system risks caused by using this tool are the sole responsibility of the user.

Finally, KeyRun is for learning and research only. It is not a substitute for a software license. When you can afford to, please buy a license directly from [JetBrains](https://www.jetbrains.com/) or [Typora](https://typora.io/). Supporting the developers helps them keep improving the tools you enjoy.
