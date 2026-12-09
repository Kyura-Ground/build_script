# X00TD LineageOS 24.0 — Linux 4.19

Run `script.sh` from an empty server directory or an Android source root with
`.repo`. The workflow follows the Lunaris script: cleanup source, repo init,
local manifest, sync, KernelSU, envsetup, lunch, installclean, build and upload.
Sync uses all available CPUs for parallel checkout and fetch work.

It selects `LineageOS/android` and local manifest branch `lineage-24.0`, installs
KernelSU from `MasMasBertelur/KernelSU` main, and builds vanilla with `lunch
lineage_X00TD-cp2a-userdebug`, `make installclean` and `m bacon`. The X00TD
BoardConfig merges `vendor/extra/ksu.config` after the base defconfig.
Signing keys are preserved. ZIP files remain in `out/target/product/X00TD/`
after upload. An upload is skipped when no matching ZIP exists.

Run the build on Linux from an empty directory:

```bash
mkdir -p X00TD-build
cd X00TD-build
curl -fLSs https://raw.githubusercontent.com/Kyura-Ground/build_script/lineage-24.0/script.sh | bash
```

The script initializes LineageOS 24.0, syncs the Kyura-Ground manifest, installs
KernelSU, builds `lineage_X00TD-cp2a-userdebug`, and uploads matching ZIP files.
