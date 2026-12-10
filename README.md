# X00TD ArrowOS-HK 13.1 — Linux 4.19

Run `script.sh` from an empty server directory or an Android source root with
`.repo`. The workflow runs cleanup source, repo init,
local manifest, sync, KernelSU, envsetup, lunch, installclean, build and upload.
Sync limits network fetches to four jobs and uses `nproc --all` checkout jobs.

It selects `ArrowOS-HK/android_manifest` branch `arrow-13.1_ext` and Kyura-Ground
local manifest branch `arrow-13.1_ext`. The manifest tracks device/common branch
`arrow-13.1_ext`, vendor branch `lineage-20.0` and kernel 4.19 branch
`lineage-24.0`. KernelSU uses `MasMasBertelur/KernelSU` branch `main`.

Vanilla builds explicitly set `ARROW_GAPPS=false` and use
`lunch arrow_X00TD-userdebug`, `make installclean` and `m bacon`. The existing
signing-key checkout is preserved. Only matching
`Arrow-v13.1_*-X00TD-*-vanilla.zip` files are uploaded; they remain in
`out/target/product/X00TD/` afterward. Upload is skipped when no matching ZIP
exists.

Offline verification:

```bash
bash -n script.sh
python3 tests/smoke.py
```

Tests mock sync, builds and uploads; they do not run a kernel/ROM build.
