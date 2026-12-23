![SuperCoin wallet review guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Wallet Review: Staking and Swap in One App

A desktop wallet that stakes, swaps and pays privately from one window.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Get <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> and compare its features against your needs.

SuperCoin-Qt is a full desktop wallet for SuperCoin (SUPER) on Windows, macOS and Linux. It keeps a copy of the blockchain and your private keys on your own computer, then handles receiving, sending, staking, anonymous SuperSend payments and in-wallet swap to BTC or USDT. There is no web login and no third party holding your balance.

<!-- ARTICLE-BODY-BEGIN -->

## What you get in the box

The wallet is a single desktop app with four jobs that most people usually do in separate tools. Hold and receive SUPER, send to any SuperCoin address, stake the balance for Proof-of-Stake rewards, and send privately with SuperSend. The swap to BTC or USDT sits in the same window, so a holder never needs to move coins to a different wallet just to change them. Each feature is described in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-desktop-wallet.md">the SuperCoin desktop wallet guide</a>.

## Staking without a separate stake pool

Because the wallet holds your keys and a copy of the chain, it can stake the balance directly. Leave it open, unlocked for staking and connected, and the app signs new blocks when your stake is chosen. Rewards depend on your balance, coin age and how much other people stake, and the app does not promise a return. The <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards guide</a> explains how the reward rate is set and why it changes.

## Privacy that is built in, not bolted on

SuperSend is part of the Send Coins tab. With Coin Control visible you tick the SuperSend box and the payment is split across mixing nodes. The optional Tor connection hides your IP address from other nodes. Neither feature asks you to install a second app, and neither one removes your duty to keep your own records. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperSend guide</a> shows how a payment is routed.

## Who it suits

If you want to hold SUPER yourself, stake it, and keep the whole workflow on one machine, the wallet fits. If you need coins to stay on an exchange for trading, you give up staking and self custody, and that trade is set out in the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-exchange-or-wallet.md">exchange or SuperCoin wallet comparison</a>.

The wallet is self custody, which means the backup is your job. There is no recovery service, no support agent who can rebuild a wallet, and no way back from a send to a wrong address. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety guide</a> covers key storage, backups and the scams that target SUPER holders.

There is also no phone app: the desktop wallet is the product. Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and read the feature set before you decide.

## FAQ

### Does the wallet cost anything to download?

The wallet is free to download for Windows, macOS and Linux. Swap rates and network fees apply to individual transactions.

### Does it support multiple coins?

It holds SuperCoin (SUPER). It also swaps SUPER for BTC or USDT inside the wallet, but its blockchain is the SuperCoin chain.

### Is there a built-in block explorer?

The transaction history lists your entries with transaction IDs. There is no separate block explorer page inside the wallet.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-desktop-wallet.md">SuperCoin desktop wallet guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperCoin SuperSend guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety</a>
