# X00TD LineageOS 20.0 — Linux 4.19

Run `script.sh` from an empty server directory or an Android source root with
`.repo`. The workflow runs source cleanup, repo init, local manifest, sync,
KernelSU setup, envsetup, lunch, installclean, build and upload. Network fetches
are limited to four jobs; checkout jobs use `nproc --all`.

It selects `LineageOS/android` branch `lineage-20.0` and Kyura-Ground local
manifest branch `lineage-20.0`. All device/common/vendor/kernel 4.19 projects
use that branch. The official base already selects the matching SDM660 CAF
HALs. Custom dependencies are supplied by the manifest rather than Lineage
roomservice, which resolves dependency names under the LineageOS organization.
The common device repository is private, so sync requires authenticated GitHub
access.

Builds are vanilla and explicitly `UNOFFICIAL`. The script clears inherited
GApps/Arrow switches and uses `lunch lineage_X00TD-userdebug`,
`make installclean`, then `m bacon`. Existing signing keys are preserved.
Only `lineage-20.0-*-X00TD.zip` files under `out/target/product/X00TD/` are
uploaded; they remain there afterward. Upload is skipped when none match.

The Arrow branches and the old `local_manifests:lineage-20` Linux 4.4 setup are
separate. This workflow does not flash or reboot a connected device.

Offline verification:

```bash
bash -n script.sh
python3 tests/smoke.py
```

Tests mock sync, build and upload; they do not compile a complete ROM or test
booting it. A full build and device test are still required for bring-up.
