# wifi-connect

## Deployment target

This repo is developed as a component of **loci-on-balena** (submodule there), which ships as a container running on a **Raspberry Pi 5**. Keep that target in mind for anything touching networking, container config, or architecture-specific behavior.

## Build & test: Docker Desktop only — no local Rust toolchain

The dev host has no `cargo`/`rustc` installed, and none should be installed. **Never suggest or run `rustup`/`cargo install` on the host.** All builds/tests go through Docker Desktop (already set up, context `desktop-linux`, daemon `linux/arm64` — matches the Rpi5 target natively, no QEMU needed).

Standard pattern — define once per shell session, reuse everywhere:

```bash
dc_cargo() {
    docker run --rm \
        -v "$(pwd)":/usr/src/app -w /usr/src/app \
        -v wifi-connect-cargo-registry:/usr/local/cargo/registry \
        -v wifi-connect-cargo-git:/usr/local/cargo/git \
        rust:1.76-bullseye \
        "$@"
}
```

- `rust:1.76-bullseye` matches CI's toolchain (`rust_toolchain: 1.76` in `.github/workflows/flowzone.yml`). `Dockerfile.template` builds with `rust:1.76-bookworm` and runs on `debian:trixie`; a bullseye build links an older glibc, so its binary also runs there.
- `Cargo.lock` is committed and CI-validated — don't run `cargo update`; `dc_cargo cargo build` resolves against the locked versions.
- The repo's own `Dockerfile.template` builds the binary from source (`cargo build --release` in a builder stage) and downloads only the static UI from the `balena-os/wifi-connect` GitHub releases. For a quick local compile or test, use `dc_cargo`.
- For anything that needs real Linux behavior the macOS host doesn't have (`/sys/class/net`, `ip`, D-Bus/NetworkManager), run it inside a container too — e.g. `nicolaka/netshoot` for quick network-namespace checks via `--network bridge` vs `--network none`. Don't assume host (macOS) behavior matches target (Linux) behavior.
- Full behavioral verification of anything touching real NetworkManager/WiFi hardware ultimately needs a real Linux host with NetworkManager and WiFi (ideally the actual Rpi5 target) — Docker Desktop on this Mac has no wireless NIC to exercise.

## Rules from incidents in this repo

- The image's `nmcli` is newer than the host NetworkManager, so every call prints a version-mismatch warning on stderr, and `--nocheck` does nothing. Keep stderr out of parsed `nmcli` output. For an error message, take the first `^Error:` line, never the first line of `2>&1`. A stub test needs `fixture_nmcli_version_warning` to see this. (ee3b6736)
- A test that overrides a timing knob can flip a production ordering and test a different system. Compare each override with the shipped value, and make the production-ordering test refute the other path's log lines. (3c70c637)
- Count the devices a rig created; `lsmod | grep` does not prove `mac80211_hwsim` loaded with the right parameters. (3c70c637)
- In AP mode `iwgetid -r` returns the device's own AP SSID, so it gives a false "connected" after an ungraceful shutdown. Check the BSSID against the upstream AP. (41efba18)

## Workflow

- Specs: `docs/specs/`. Plans: `docs/plans/`.
- `README.md` is the public-facing doc — don't restructure it casually; add new `docs/*.md` files for deeper internal explanations instead.
