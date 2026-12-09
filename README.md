# X00TD LineageOS 24.0 — Linux 4.19

Run `script.sh` from an empty server directory or an Android source root with
`.repo`. The workflow follows the Lunaris script: cleanup source, repo init,
local manifest, sync, KernelSU, envsetup, lunch, installclean, build and upload.
Sync limits network fetches to four jobs and checkout work to eight jobs.

It selects `LineageOS/android` and local manifest branch `lineage-24.0`, installs
KernelSU from `MasMasBertelur/KernelSU` main, and builds vanilla with `lunch
lineage_X00TD-cp2a-userdebug`, `make installclean` and `m bacon`. The X00TD
BoardConfig merges `vendor/extra/ksu.config` after the base defconfig.
Signing keys are preserved. ZIP files remain in `out/target/product/X00TD/`
after upload. An upload is skipped when no matching ZIP exists.

Offline verification:

```bash
bash -n script.sh
python3 tests/smoke.py
```

Tests mock sync, builds and uploads; they do not run a kernel/ROM build.
