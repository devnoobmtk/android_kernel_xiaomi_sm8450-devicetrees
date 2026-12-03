# 90 Hz increment (beta)

Experimental 90 Hz timing for the `l10-42-02-0a` panel. Based on the normal
`lineage-24.0` tree (5.10 kernel), not the 6.6 beta.

- Adds `timing@2` to the panel and board device trees.
- Opt-in manifest: `local_manifests/z-ingres-90hz-beta.xml`.

Enable with `BETA_90HZ=1 bash ~/build-ingres.sh`. Not validated on hardware yet —
first test with `fastboot boot`, collect logs and adjust as needed. Rollback:
use `lineage-24.0`.

Credits: kingD2N and upstream LineageOS / Ingres-Centre.
