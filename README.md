# Vehicle Tracker Remover

1-click strip anti-theft trackers, immobilizers, alarms, locks, and stolen flags, register any vehicle as your protagonist's Personal Vehicle, with Auto-Strip on Enter and an F10 menu.

A [VIper](https://github.com/viper-community/viper) mod for GTA VI. Install it from the mod store
in the VIper launcher.

## Building

```sh
rustup target add x86_64-pc-windows-msvc
cargo build --release --locked
```

The DLL is `target/x86_64-pc-windows-msvc/release/viper_vehicle_tracker_remover.dll`.

## Releasing

Bump `version` in `Cargo.toml`, add a `## v<version>` section to `CHANGELOG.md`, and merge the
change into `main` through a pull request. GitHub Actions builds and attests the DLL, and the
VIper marketplace publishes it after its checks. See
[docs/mod-repos.md](https://github.com/viper-community/viper/blob/main/docs/mod-repos.md).

Don't edit `.github/` or `CODEOWNERS`: they come from the VIper template.

## License

GPL-3.0-or-later. See `LICENSE`.

## Credits

- **□ΞnCrypTΞD□** (`@.encryptedstudios`, [Discord](https://discord.com/users/455448854045786113)) — claimed & built tracker removal
- **MadeByBenji** (`@requi8m`, [Discord](https://discord.com/users/237959131271528449)) — original mod request (remove vehicle tracker)
- **ZeOliphant96** (`@zeoliphant21`, [Discord](https://discord.com/users/332534181823512576)) — Register as Personal Vehicle request
