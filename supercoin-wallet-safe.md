![SuperCoin wallet safe key storage guide](assets/supercoin-wallet-article-banner.png)

# Is the SuperCoin Wallet Safe? Key Storage Explained

Self custody puts the keys on your computer and the backup in your hands.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> from the release page only.

SuperCoin-Qt is safe in the same way any self-custody wallet is safe: it holds your private keys in a wallet file on your own computer, so no company can freeze your balance or move your coins. The trade is that nobody can restore the wallet for you. Encrypt the wallet, back up the wallet file, keep the copies offline and never share the passphrase or the keys.

<!-- ARTICLE-BODY-BEGIN -->

## Where the keys actually live

Your private keys sit in the wallet file on your machine, and every transaction is signed there. Nothing about your balance depends on a company staying online. That is the strength of the design and the reason the backup is essential. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-desktop-wallet.md">SuperCoin desktop wallet guide</a> lists the tabs and the two menu items, Encrypt Wallet and Backup Wallet, that do the protective work.

## Protect the wallet in three steps

1. Open Encrypt Wallet and set a long, unique passphrase. Keep the passphrase on paper, stored apart from the computer.
2. Open Backup Wallet to save a copy of the wallet file. Back up again whenever you create new addresses.
3. Copy the backup to a USB drive or other offline media and store it in more than one safe place.

The step-by-step version with the passphrase rules is in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">how to encrypt the SuperCoin wallet</a>.

## What exposure looks like and what to do

A drained balance, an unexpected send you never made, or a message that asked for your passphrase are all signs of exposure. Create a new encrypted wallet on a clean computer, move the remaining coins to it at once, and keep every message, address and transaction ID as evidence for the police. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-support-scam.md">SuperCoin support scam guide</a> lists the requests that no real support service makes.

## What the wallet never promises

SuperCoin is a cryptocurrency, not a bank account. The price of SUPER can rise or fall, no staking return is fixed, and a confirmed payment cannot be reversed. Only the owner of a receiving address can send coins back. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> and check the file name before you install anything.

## FAQ

### Does SuperCoin support ever ask for my passphrase?

No. No legitimate service asks for your passphrase, private keys or wallet file, or for a payment to unlock the wallet.

### Can an exchange hold SUPER for me?

Yes. An exchange holds the keys while your coins sit there. Staking, however, happens only from your own wallet.

### What does the RPC port have to do with safety?

The wallet uses local ports for wallet commands. Port 19391 is a local control port and must never be opened to the internet.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">Encrypt the SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-support-scam.md">SuperCoin support scams</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">Back up the SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-rpc-port.md">Keep the RPC port local</a>
