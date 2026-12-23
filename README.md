![SuperCoin wallet download guide](assets/supercoin-wallet-proof-stake-app-banner.png)

# SuperCoin Wallet

The official desktop wallet for the SuperCoin (SUPER) Proof-of-Stake network.

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) | `99c2a3e050cdaedec00e7782bb59eb442e5edd89fa7c348e1aae76988a896c15` |
| [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) | `3435a5f44e96419b9dc03d85269b4ab6dfa04ae6da007498fa0a37079acd5d31` |
| [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) | `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585` |
<!-- SHA256-END -->


> SuperCoin-Qt holds your keys on your own computer. Stake SUPER, send it privately with SuperSend and swap it for BTC or USDT from one window.

## What SuperCoin Wallet solves for a SUPER holder

SuperCoin (SUPER) has been a pure Proof-of-Stake cryptocurrency since wallet version 2.1.2 in August 2014, and the SuperCoin-Qt desktop wallet is the tool that runs it. The app keeps a copy of the SuperCoin blockchain and your private keys on your own computer, then signs every payment and every staking block there. Nobody else holds your balance, and no company can freeze it. When you hold SUPER in the desktop wallet, your coins are ready to stake while the app is open, you can send an anonymous SuperSend payment in a few clicks, and you can swap SUPER for BTC or USDT without moving coins to another service. The wallet is a full desktop app for Windows, macOS and Linux, so the same install, the same backup file and the same guides work across all three systems. Start from the release above, let the wallet synchronise, encrypt it and back up the wallet file before any coins arrive.

## Main tasks in the wallet.

- Hold and receive SUPER. Open the Receive tab, create an address and share it. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-receive.md">How to receive SuperCoin</a> shows the steps and the confirmation wait.
- Send SUPER to any SuperCoin address. Check the address ends before you confirm, as <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-network-address.md">the SuperCoin network and address checks</a> explain.
- Stake your balance for Proof-of-Stake rewards while the wallet is open and unlocked. <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">How to stake SuperCoin</a> covers the routine from first deposit to first reward.
- Send a private payment with SuperSend, the anonymous send option added in version 2.1.2. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">The SuperSend payment guide</a> lists each click.
- Swap SUPER for BTC or USDT with your keys staying on your computer. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-swap-btc-usdt.md">The in-wallet swap guide</a> shows where the rate appears.
- Protect the keys. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">Encrypt your SuperCoin wallet</a> before the first coin, then keep an offline backup of the wallet file.

## Common problems and quick fixes

- The wallet stops at a block. Reopen it on the current release and check the peer port, following <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a>.
- The balance looks empty after a restart. The wallet has not synced yet. Wait for the block count to reach the top.
- Staking does not start. Check that the wallet is unlocked for staking, fully synced and the coins are mature; <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-not-working.md">SuperCoin wallet not staking</a> lists the four causes.
- A payment has not arrived. Compare the transaction ID on both sides with <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-transaction-not-arrived.md">SuperCoin transaction not arrived</a>.
- A message asks for your passphrase. No real support asks for it, and <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-support-scam.md">SuperCoin support scams</a> lists the requests that prove a scam.
- The installer looks wrong. Check the SHA-256 value as <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-verify-download.md">how to verify a SuperCoin download</a> describes.

## What the network runs on

SuperCoin launched in May 2014 on a hybrid X11 Proof-of-Work and Proof-of-Stake chain, and version 2.1.2 moved it to pure Proof-of-Stake. Blocks now arrive about every 20 seconds, a payment needs 3 confirmations and a newly minted stake needs 50. The chain history, the 5% launch mini-IPO and the superblocks are set out in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">what SuperCoin is</a>, and the difference between the two consensus models is in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">SuperCoin Proof-of-Stake vs Proof-of-Work</a>. Ports 19390 and 19391 are described in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports</a>.

## Questions people ask

### How do I update the wallet?

Back up the wallet file, close the old wallet, install the new release over it and open it. The steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-install-update.md">how to update SuperCoin Wallet</a>.

### Can anyone recover my wallet for me?

No. Only your own backup and passphrase can restore a wallet. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-restore.md">Restoring a SuperCoin wallet</a> shows the procedure on a new computer.

### Is the wallet encrypted by default?

Open Encrypt Wallet and set a long, unique passphrase before the first coin arrives. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">The encryption guide</a> covers the details.

### Where is the phone app?

The desktop wallet for Windows, macOS and Linux is the product. There is no SuperCoin phone app.

## How to install SuperCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe">supercoin-wallet-v2.01.12-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `99c2a3e050cdaedec00e7782bb59eb442e5edd89fa7c348e1aae76988a896c15`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg">supercoin-wallet-v2.01.12-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `3435a5f44e96419b9dc03d85269b4ab6dfa04ae6da007498fa0a37079acd5d31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip && unzip -o app.zip && chmod +x supercoin-wallet && ./supercoin-wallet
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip">supercoin-wallet-v2.01.12-linux.zip</a>.
2. Extract the archive.
3. Run `supercoin-wallet`.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
sha256sum app.zip
```


## About SuperCoin Wallet

SuperCoin Wallet is the official desktop wallet for SuperCoin (SUPER), a pure Proof-of-Stake cryptocurrency live since May 2014. The wallet runs on its own SuperCoin blockchain, keeps your keys on your computer, and gives you staking, SuperSend and swap in one app. Guides for every task sit in the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides">SuperCoin Wallet guides repository</a> and the <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides">SuperCoin staking guides repository</a>. Download the current release above and check the SHA-256 values before you install.
