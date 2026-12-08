# Plan

- [ ] Confirm that no workflow references `TORAKU_PROVISIONING_PROFILE`.
- [ ] Confirm that the most recent release ran after the workflow stopped referencing the secret.
- [ ] Delete the `TORAKU_PROVISIONING_PROFILE` secret from `nvictor/toraku` after both checks pass.
- [ ] Verify that `TORAKU_PROVISIONING_PROFILE` is absent from the repository's GitHub secrets.
- [ ] Optionally delete the Toraku provisioning profile in the Apple Developer portal if nothing else uses it.
