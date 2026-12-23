![Unitus Wallet desktop wallet and full node](assets/unitus-wallet-desktop-node-app-banner.png)

# Unitus Wallet: Desktop Wallet and Full Node for UNITUS (UIS)

Open-source desktop wallet and full node for the UNITUS (UIS) proof-of-work network.

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |

## SHA-256 checksums.
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) | `a0369c5db4f6f2fe045b8792b3f83eac393d4c2700ce705681dd453092781fe8` |
| [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) | `697b13a2bbfbd826c36ca673a69a317a17b68815b959d251841eb26964161494` |
| [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) | `560e655f5b0395f580a2f6910ff197c6f46acd1ca8546664ee3fb6049e12f828` |
<!-- SHA256-END -->


> One official wallet for your UIS keys, your own copy of the chain and your private transactions.

## What Unitus Wallet gives you

Unitus Wallet is the official desktop wallet and full node for the UNITUS (UIS) network, written for Windows, macOS and Linux. The application holds your private keys, creates receiving addresses, signs transfers and shows the chain state, while a full node runs beside it. The node checks every block and transaction against the network rules, so the balance you see comes from your own copy of the chain rather than from a third-party service. UNITUS is a fair-launch, multi-algorithm proof-of-work coin with no premine. The wallet supports the five network algorithms: Lyra2REv2, Skein, Argon2d, X11 and Yescrypt. Every algorithm can be merge-mined, and the network targets one block a minute overall. A transfer pays a fee of at least 0.01 UIS, and mined rewards need 180 confirmations before they can be spent. Use the wallet on a computer you control, keep the wallet file backed up and encrypt it with a passphrase.

## Everyday wallet tasks

The first step for any new user is to get the official build from the release and check the file hash before running it. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md">Unitus Wallet download guide</a> lists the Windows, macOS and Linux files and the SHA-256 values from the release page.

Install the build on your system and open the wallet. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-windows.md">Windows installation steps</a> and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-macos.md">macOS installation steps</a> cover the common first-run messages, and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-linux.md">Linux installation steps</a> explain how to extract the ZIP archive and start the program.

On first start the node downloads and validates the blockchain block by block. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">wallet sync guide</a> explains how to read the block height and peer count while the sync runs, and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md">stalled sync fix guide</a> lists the first checks when the height stops moving.

Create a receiving address and send UIS from the send screen. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-receive.md">receiving and sending guide</a> shows the address, amount and fee fields, and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-fees.md">wallet fee guide</a> explains the 0.01 UIS minimum and why a low fee is rejected.

Protect the keys before you hold a balance. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-encrypt.md">encryption steps</a> show how to set a passphrase, and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup guide</a> shows where the data directory and wallet file sit on each system.

Move coins inside the wallet with the swap tab. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap.md">swap guide</a> walks through the direction, amount, rate and confirmation screens, and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap-safety.md">swap safety notes</a> list the points to check before you confirm.

When something goes wrong, read the error or log first. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-transaction-rejected.md">rejected transaction guide</a>, the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-start.md">startup error guide</a> and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md">rescan guide</a> cover the most common cases.

## Common problems and quick fixes

A balance that looks wrong or a transfer that will not send usually comes from a node that has not finished syncing. Check the block height and the peer count, then follow the stalled sync fix. If the wallet reports a fee or input error, raise the fee above the minimum or wait for mined rewards to mature. If the app does not open, read the first error in the debug log and check that only one copy is running. If you moved an old wallet file from a release before 0.9.7, follow the legacy upgrade steps instead of sending from the old wallet. For every problem, start from the current release linked in the downloads block above, because the current build carries the chain rules and the fixes that the network requires.

## Questions people ask

### Is Unitus Wallet free to use?
Yes. The software is open source, and the project does not charge a fee to download or run the wallet. A network fee of at least 0.01 UIS applies to each transfer and goes to the miner who includes it.

### Does Unitus Wallet need the full blockchain?
Yes. The desktop wallet runs a full node, so it downloads and checks the whole chain. The sync takes longer on first start and needs free disk space, and later starts only catch up with new blocks.

### Can I restore my wallet on another computer?
Yes. Copy the wallet file from your backup into the data directory of a fresh install on the other computer, start the wallet and let it sync. Test the restore while you still have the original machine so you know the backup works.

### Is there a mobile app?
The official product is the desktop wallet and full node for Windows, macOS and Linux. The guides in this account focus on the desktop application and the node it runs.

## About and license

Unitus Wallet is the official open-source desktop wallet and full node for the UNITUS (UIS) network. The companion repositories in this account hold step-by-step wallets guides, node guides, mining guides, the cpuminer build information and the installer helper. The software is governed by the open-source license in this repository; read the license file before you redistribute the software or include it in another product. Report security issues privately as described in the repository security policy, and never share your wallet file, private keys, recovery words or passphrase with anyone.

## How to install Unitus Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe">unitus-wallet-v0.14.2.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `a0369c5db4f6f2fe045b8792b3f83eac393d4c2700ce705681dd453092781fe8`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg">unitus-wallet-v0.14.2.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `697b13a2bbfbd826c36ca673a69a317a17b68815b959d251841eb26964161494`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip">unitus-wallet-v0.14.2.4-linux.zip</a>.
2. Extract the archive with your archive tool.
3. Open a terminal in the folder with the extracted files.
4. Make the program file executable: `chmod +x <program-file>`.
5. Start the program: `./<program-file>`.

Check the download: run the command below and compare the result with `560e655f5b0395f580a2f6910ff197c6f46acd1ca8546664ee3fb6049e12f828`.

```bash
sha256sum unitus-wallet-v0.14.2.4-linux.zip
```

