# Signer fingerprints

The fingerprints of the keys that sign the releases of svelderrainruiz/ecosystem. The installer specification of that repository asks for them: a release is a Git tag signed with an SSH key and the signer's fingerprint is published (D-R6-1), and the installer shows the fingerprint on the first run so that the user compares it with the fingerprints published in two independent places before anything is built (INST-REQ-001). This page is the second place; the first is the page of each release. Written by the lead on 17 December 2026 (wiki first). Both repositories are public.

| Release | Tag object | Signed at | Key | Fingerprint (the form `ssh-keygen -lf` prints) | The same digest as 64 lowercase hex digits |
| --- | --- | --- | --- | --- | --- |
| v0.1.0 | `3892b2679da532faaf13c1d345e4e1f6c5c88d6f` | 2026-12-17T17:09:09Z | ED25519 | `SHA256:5tjHYlXbsvTKMmMXWiAlBWxZW6srHAk3618EVJD4Q2E` | `e6d8c76255dbb2f4ca3263175a2025056c595bab2b1c0937eb5f045490f84361` |

How the two values of the row were read on 17 December 2026 (times are the clock of the lead's PC): the fingerprint by `ssh-keygen -lf` on the public key of the signer (18:09+01:00); the hex digits as the SHA-256 of the public key's 51 bytes, computed by the lead (18:10+01:00).

How the signature of the tag was checked on 17 December 2026 at 18:10:00+01:00: with `gpg.format` set to `ssh` for the command and an allowed signers file holding the tagger's email (`156447188+svelderrainruiz@users.noreply.github.com`) and the public key of the signer, `git tag -v v0.1.0` printed `Good "git" signature for 156447188+svelderrainruiz@users.noreply.github.com with ED25519 key SHA256:5tjHYlXbsvTKMmMXWiAlBWxZW6srHAk3618EVJD4Q2E` and exited 0.

The public key of the signer is not published on this page; whoever verifies a signature receives it from the signer.

Rules of this page: one row per signed release. A row is not edited after its release is published (a release of svelderrainruiz/ecosystem cannot be changed once published). A new signing key gets a new row and a new release, never a changed row.
