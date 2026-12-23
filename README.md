![DogeCash Wallet proof-of-stake desktop wallet](assets/dogecash-wallet-staking-proof-of-stake-desktop-app-banner.png)

# DogeCash Wallet - Official DOGEC Desktop Wallet

Stake DOGEC, run a masternode and exchange to USDT or fiat from one desktop wallet.

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) | `d3f1a7248e4967807580826163dc65447684d12f8fc56bbd4fee596be530ac8a` |
| [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) | `a9b2e0ab2f72476ccf5cdb4746adf9c9d1399321e8e6c02b5f6f47cc924d59b2` |
| [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) | `cf144ad96752f18892bc92ab284f9aa7e9db7f9ccdb8eaf03ea224d7d3f49fe9` |
<!-- SHA256-END -->


> Free, open source and self-custodial: your keys stay in wallet.dat on your own computer.

## What DogeCash Wallet does for DOGEC holders?

DogeCash Wallet is the DogeCash Core desktop wallet: a Qt full-node wallet for the DOGEC network, built for Windows, macOS and Linux. It keeps your keys in wallet.dat on your own computer, with no account, no email and no custodian. The wallet syncs the DOGEC chain itself, shows sync progress and block height in the status bar, and checks wallet.dat integrity on launch.

DOGEC runs on proof of stake with a tier-two masternode network, and the wallet covers both routes. Unlock a synced wallet to stake DOGEC, or run a masternode from the built-in wizard and status view. SHIELD shielded transactions powered by zk-SNARKs sit in the same build, together with governance proposal and voting screens.

Version 5.5.2 includes in-wallet exchange from DOGEC to USDT, USD, EUR or GBP and a bank cash-out journey for fiat. A holder can move from staking rewards to a bank withdrawal without leaving the application. The wallet is free, open source under the MIT license and actively maintained by the DogeCash project.

## Main tasks in the DogeCash desktop wallet

- **Stake DOGEC.** Unlock a synced wallet and leave it open; the [DogeCash staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md) shows the conditions for rewards.
- **Run a masternode.** Lock 15,000 DOGEC as collateral and send the start signal; the [DogeCash masternode setup guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-masternode-setup.md) covers the wizard and server files.
- **Delegate with cold staking.** Hand the staking work to a node while the coins stay in your wallet; the [cold staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-cold-staking.md) explains whitelisting and payouts.
- **Repair a stalled wallet.** Rebuild chain state from a verified snapshot; the [DogeCash wallet not syncing fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md) covers the full repair order.
- **Back up and restore wallet.dat.** Copy the file before an update and place it back in the data directory; the [wallet.dat restore steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md) show the folder for each system.
- **Exchange DOGEC to USDT or fiat.** Convert inside the wallet and cash out to a bank account; the [DogeCash exchange guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-exchange-usdt.md) walks through the screens.
- **Vote in governance.** Read proposals and cast a vote with an active masternode from the [governance voting guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-governance-voting.md).
- **Send private transactions.** Choose the SHIELD option on the send screen, as the [SHIELD privacy guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-shield-privacy.md) describes.
- **Update without losing rewards.** Install the new build over the old data folder, following the [reward-safe update path](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-without-losing-rewards.md).

## Common problems and quick fixes

| Symptom | First fix |
| --- | --- |
| Status bar stuck or behind | Install the current release, then run Repair in the wallet repair view |
| Balance reads zero after a restore | Confirm the wallet.dat sits in the data directory the wallet opens |
| Masternode shows Missing | Check the server, the 15,000 DOGEC collateral and the start signal |
| Exchange screen missing | Update to version 5.5.2 from the release page |
| Fork warning on screen | Let Repair rebuild chain state before you unlock for staking |

## Questions people ask

### Is DogeCash Wallet free and open source?

Yes. The wallet is free to download and use, open source under the MIT license, and needs no account, email or custodian. Your keys stay in wallet.dat on your computer.

### Does DogeCash have a seed phrase?

No. The wallet keeps keys in wallet.dat with a passphrase, so the restore path uses the file and its passphrase. The [seed phrase explainer](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md) covers what that means for backups.

### Where do I download the official wallet?

The download table at the top of this page lists the Windows, macOS and Linux files for version 5.5.2. Compare the SHA-256 value after download with the table under SHA-256 checksums.

### Can I exchange DOGEC to a bank account?

Yes. Version 5.5.2 converts DOGEC to USDT, USD, EUR or GBP inside the wallet and includes a bank cash-out journey. The [bank cash-out guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-bank-cash-out.md) shows the steps after the conversion.

## How to install DogeCash Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe">dogecash-core-wallet-v5.5.2-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d3f1a7248e4967807580826163dc65447684d12f8fc56bbd4fee596be530ac8a`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg">dogecash-core-wallet-v5.5.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `a9b2e0ab2f72476ccf5cdb4746adf9c9d1399321e8e6c02b5f6f47cc924d59b2`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip && unzip -o app.zip && chmod +x dogecash-5.5.1/bin/dogecash-qt && ./dogecash-5.5.1/bin/dogecash-qt
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip">dogecash-core-wallet-v5.5.2-linux.zip</a>.
2. Extract the archive.
3. Run `dogecash-5.5.1/bin/dogecash-qt`.

Check the download: run the command below and compare the result with `cf144ad96752f18892bc92ab284f9aa7e9db7f9ccdb8eaf03ea224d7d3f49fe9`.

```bash
sha256sum app.zip
```


## About and license

DogeCash launched in 2018 as a community-driven cryptocurrency with proof of stake, masternodes, governance and SHIELD privacy. DogeCash Wallet is the official desktop wallet for the DOGEC network, developed on the dogec-project GitHub account. The source code is released under the MIT license, and the full license text is in the COPYING file of this repository.
