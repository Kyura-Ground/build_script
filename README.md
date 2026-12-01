# X00TD ArrowOS-HK 13.1 — Linux 4.19

Run `script.sh` from an empty server directory or an Android source root with
`.repo`. The workflow runs cleanup source, repo init,
local manifest, sync, KernelSU, envsetup, lunch, installclean, build and upload.
Sync limits network fetches to four jobs and uses `nproc --all` checkout jobs.

It selects `ArrowOS-HK/android_manifest` branch `arrow-13.1` and Kyura-Ground
local manifest branch `Arrow`, which tracks the matching device/common/vendor/
kernel 4.19 branches. The common device repository is private, so source sync
requires authenticated GitHub access.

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
