![SuperCoin desktop wallet features guide](assets/supercoin-wallet-article-banner.png)

# What the SuperCoin Desktop Wallet Does

SuperCoin-Qt holds your keys, sends SUPER, stakes it and swaps it.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> for your system before you follow the guide.

SuperCoin-Qt is the full desktop wallet for SuperCoin. It keeps a copy of the blockchain, stores your private keys on your own computer and signs every transaction there. You can hold SUPER, receive it on a fresh address, send it to any SuperCoin address, stake it for rewards, make a SuperSend payment and swap it for BTC or USDT without leaving the app.

<!-- ARTICLE-BODY-BEGIN -->

## One app for the whole balance

The wallet is not a light client that asks a server for your balance. It downloads the full SuperCoin chain, checks it locally, then shows your coins. That is what makes it possible to stake from the app, because the keys that sign a new block never leave your machine. The coin itself and its history are covered in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">what SuperCoin is</a>, and this guide stays on the wallet.

## The tabs you will use

- Receive creates an address you can copy and give to a payer. Make a new one for each payment and back up the wallet file again after you do.
- Send Coins takes the recipient address and the amount. The Coin Control area at the bottom of that tab carries the SuperSend tick box.
- Transaction history lists what you sent, received and staked, with the transaction ID for each entry.
- Settings, then Options, holds the Display tab where you tick Display Coin Control Features.
- Encrypt Wallet and Backup Wallet sit in the wallet menu and protect the wallet file and passphrase.

## Staking runs while the window is open

Leave SuperCoin-Qt open, online and synchronised and the wallet stakes your balance for you. Encrypted wallets must be unlocked for staking, and the option to unlock for staking only lets the wallet sign new blocks without allowing sends. Rewards are not a fixed rate, so read the reward notes in your own wallet before you count on any figure.

## A private send is one tick away

SuperSend arrived in version 2.1.2 and it lives in the same Send Coins tab. Once Coin Control is visible, tick SuperSend (anonymous send) to route the payment through decentralised mixing nodes. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperSend anonymous payment guide</a> lists the clicks in order and explains what the feature hides and what it does not.

## Swap, keys and records

The wallet swaps SUPER for BTC or USDT directly, and your keys stay on your computer during the swap. The amount you receive depends on the rate shown when you confirm, so keep a record of every swap for your own bookkeeping. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-swap-btc-usdt.md">SuperCoin wallet swap guide</a> shows where the rate appears and what to write down.

When you are ready, install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and let it synchronise fully before you move coins in.

## FAQ

### Is SuperCoin-Qt a node or a web wallet?

It is a full desktop wallet that keeps a copy of the chain and your keys on your computer. No website holds your balance for you.

### Where is my balance stored?

Your keys live in the wallet file on your computer. The balance you see is read from the blockchain copy that the wallet keeps in step.

### Can I run the wallet on two computers?

You can open the same wallet file on a second computer by restoring your backup there. Keep one copy in active use so you do not confuse yourself with two sets of transactions.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">What SuperCoin is</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperCoin SuperSend guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-swap-btc-usdt.md">SuperCoin wallet swap guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">SuperCoin wallet backup</a>
