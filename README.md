# seedlab-12w

Standalone BIP39 12-word mnemonic generator and multi-chain balance checker with zero runtime dependencies. Generates 128-bit CSPRNG mnemonics, derives Bitcoin and EVM addresses via PBKDF2-HMAC-SHA256, and logs confirmed balances.

## Download

[Latest release](../../releases/latest)

Supports Windows, macOS, and Linux.

Extract the archive for your OS and launch from a terminal:

```bash
./seedlab-12w --words 12 --probe
```

On Windows, run `.\seedlab-12w.exe --help` for worker count and output encryption flags.

## Result

![seedlab-12w balance output](assets/seedlab-result1-167ac6.jpg)

Positive-balance hits are saved to `found_wallets.txt` with the mnemonic, BIP44/BIP84 derivation path, public address, and confirmed balance, encrypted at rest with AES-256-GCM.

---
*Provided under the [MIT License](LICENSE) for authorized wallet auditing, cryptographic research, and deterministic BIP39 test vectors.*