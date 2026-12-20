# AirNox Wallet

**Non-custodial multichain secured wallet with an air-gapped offline signer.**

Bitcoin, Ethereum and other EVM networks, TRON, TON, Solana and Sui in one native
desktop app. Your keys belong to you alone, and they can live on a phone that
never goes online. Mass-adoption security for everyone.

**[Download the latest release](https://airnox.app/download)**
| [airnox.app](https://airnox.app)

## Why AirNox

**An offline signer you already own.** Install
[AirNox Vault](https://github.com/AirNoxWallet/android-airnox-vault) on an Android
phone and it becomes your signer. The private keys stay on the phone; the computer
prepares a transaction, the phone shows what it does and signs it. The two talk
over QR codes, Bluetooth LE or NFC, through an encrypted session.

**Strong protection on the desktop too.** Prefer to keep a wallet on the computer?
Its keys are encrypted with device linked GPU brutforce protected crypto container under your password.

**Native, fast and compact.** Written in C++ and Qt, as a real desktop native app.

**Made to catch a swapped address.** Every address has its own picture, the same
on the computer and on the phone. The wallet warns you about an address that looks
like one of yours, marks suspicious transactions, and checks tokens against a
verified list.

## What you can do

- Keep several wallets in one profile, and see all networks in one place.
- Send, receive, and schedule a send for later.
- Swap with quotes from several providers side by side.
- Use web3 sites through the
  [AirNox browser extension](https://github.com/AirNoxWallet/airnox-browser-extension).
  The keys stay out of the browser, and you approve every request in the wallet.
- Give AI agents controlled access through the built-in MCP server: you choose the
  wallets, the operations and the limits.

## Get started

1. Download the file for your system from
   [airnox.app/download](https://airnox.app/download) or from the
   [releases](https://github.com/AirNoxWallet/airnox-desktop-wallet/releases):
   take the newest one that has a file for your system.
2. Check its signature, as below.
3. **Windows:** run the installer. If Windows asks about the publisher, choose
   "More info", then "Run anyway". **Linux:** make the AppImage executable with
   `chmod +x FILE` and start it; on some systems it needs the `fuse3` package.
   **macOS** (Apple silicon, 14.4 or newer): open the disk image and drag AirNox
   Wallet to Applications. macOS stops its first start: close the warning with
   "Done", then press "Open Anyway" in System Settings, Privacy & Security.
4. Create a wallet or import yours, and write the recovery phrase down on paper.

## Check your download

Every release carries a list of SHA-256 sums signed with the AirNox release key.
Put `SHA256SUMS` and `SHA256SUMS.minisig` next to your file, install
[minisign](https://jedisct1.github.io/minisign/), and run in that folder:

```sh
minisign -Vm SHA256SUMS -P RWQPixsDU6H1hm21JtF89Oj20UgZMkuuIBB311rIpaXNfmMoLGDBAI1n
```

It prints `Signature and comment signature verified`. Then check the file itself.
On Linux this prints the name of your file and `OK`:

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

On macOS the same check is:

```sh
shasum -a 256 --ignore-missing -c SHA256SUMS
```

On Windows, in PowerShell, this prints `True` (put the name of your file in place
of `FILE`):

```powershell
Select-String -Quiet (Get-FileHash FILE).Hash SHA256SUMS
```

If a command prints anything else, delete the file and download it again.

## Contact

Questions and ideas: support@airnox.app. Vulnerabilities: security@airnox.app,
please not in a public issue.

AirNox never asks for your recovery phrase, your password or your keys.
