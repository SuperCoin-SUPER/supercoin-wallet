![SuperCoin what is SuperCoin guide](assets/supercoin-wallet-article-banner.png)

# What Is SuperCoin (SUPER)? The 2014 Proof-of-Stake Coin

SuperCoin is a pure Proof-of-Stake coin with its own desktop wallet.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Start with <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> and the explanation below.

SuperCoin (ticker SUPER) is a cryptocurrency that launched in May 2014 with its own blockchain. Since August 2014 it has run on pure Proof-of-Stake, so the holders who keep their wallet open and unlocked create the new blocks. The same desktop wallet carries SuperSend, an anonymous send option, and a swap from SUPER to BTC or USDT.

<!-- ARTICLE-BODY-BEGIN -->

## SuperCoin in one paragraph

SuperCoin is digital money that you keep in your own wallet and send straight to another person, with no bank in the middle. The ticker is SUPER, and the network is kept running by people who stake their coins rather than by mining hardware. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-desktop-wallet.md">SuperCoin desktop wallet features</a> put holding, sending, staking, SuperSend and swap into one desktop app.

## Four dates that explain the coin

- May 2014 opened the network. The first SuperCoin-Qt wallet launched with a hybrid X11 Proof-of-Work and Proof-of-Stake chain.
- June 2014 was the public launch, with exchange listings following the wallet release.
- July 2014 was when holders were already sending SUPER and earning staking rewards.
- August 2014 brought wallet version 2.1.2. That release added SuperSend and moved the whole network to pure Proof-of-Stake.

The switch from mining to staking is set out side by side in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">SuperCoin Proof-of-Stake compared with Proof-of-Work</a>, including what X11 did in the mining years.

## Supply, premine and superblocks

Launch funding was a mini-IPO of 5% of the Proof-of-Work coins, and there was no other premine. The Proof-of-Work years also had bonus blocks: one every 3 hours paid 4 times the normal reward, one a day paid 16 times, and one every 5 days paid 128 times. On the Proof-of-Stake side, a superblock adds a 1,024-coin bonus to a normal stake, with roughly a 1 in 5 million coin-day chance.

New blocks arrive about every 20 seconds. A transaction needs 3 confirmations, which take about 1 minute on average.

## How a holder earns SUPER today

Staking does the work. Hold SUPER in the wallet, leave the app open and connected, unlock it for staking, and the balance helps secure the chain. Rewards vary with the size of your stake, how long the coins have matured and how much of the supply other people are staking. The <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a> shows the exact steps from the first deposit to the first reward.

## One chain, one wallet

SuperCoin runs on its own blockchain and is not a token on another network. There is no contract address to add to a third-party wallet, and no phone app: the desktop wallet is the product. Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin wallet release</a> for Windows, macOS or Linux, then encrypt the wallet and back up the wallet file before any coins arrive.

## FAQ

### What is the SuperCoin ticker?

The ticker is SUPER. You will see it written as SuperCoin (SUPER) on exchange listings and in wallet screens.

### When did SuperCoin launch?

The network and the first wallet went live in May 2014 in a soft launch. The public launch and the first exchange listings followed in June 2014.

### Does SuperCoin run on Solana?

No. SuperCoin has its own blockchain, so SUPER never needs a Solana address or a wrapped token contract.

### Can I mine SuperCoin?

No. The chain has run on pure Proof-of-Stake since August 2014, and new coins come from staking in the wallet.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-desktop-wallet.md">SuperCoin desktop wallet features</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">SuperCoin Proof-of-Stake vs Proof-of-Work</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety</a>
- https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest
