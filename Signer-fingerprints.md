# Signer fingerprints

The fingerprints of the keys that sign the releases of svelderrainruiz/ecosystem. The installer specification of that repository asks for them: a release is a Git tag signed with an SSH key and the signer's fingerprint is published (D-R6-1), and the installer shows the signer's fingerprint on the first run so that the user compares it with the fingerprints published in two independent places before anything is built (INST-REQ-001). This page is the second place; the first is the page of each release. Written by the lead on 17 December 2026 (wiki first). Both repositories are public.

| Release | Tag object | Signed at | Key | Fingerprint |
| --- | --- | --- | --- | --- |
| v0.1.0 | `3892b2679da532faaf13c1d345e4e1f6c5c88d6f` | 2026-12-17T17:09:09Z | ED25519 | `SHA256:5tjHYlXbsvTKMmMXWiAlBWxZW6srHAk3618EVJD4Q2E` |

The fingerprint is written in the form `ssh-keygen -lf` prints for a public key; the lead read it from the public key of the signer on 17 December 2026 at 18:09+01:00 (the clock of the lead's PC). That day is the day of the record, not a date in the future: the tag object carries GitHub's own stamp 2026-12-17T17:09:09Z, and the clock of the lead's PC read 17 December 2026 when this page was written. The installer reads its signer fingerprint as 64 hexadecimal digits (`installer/trust.py`, the fingerprint file format); the value it expects is a matter of the installer's own documentation, not of this page.

How the signature of the tag was checked on 17 December 2026 at 18:10:00+01:00: with `gpg.format` set to `ssh` for the command and an allowed signers file holding the tagger's email (`156447188+svelderrainruiz@users.noreply.github.com`) and the public key of the signer, `git tag -v v0.1.0` printed `Good "git" signature for 156447188+svelderrainruiz@users.noreply.github.com with ED25519 key SHA256:5tjHYlXbsvTKMmMXWiAlBWxZW6srHAk3618EVJD4Q2E` and exited 0. The fingerprint of the row is the one this line names: whoever holds the public key can read the row's value again with the same two commands.

The public key of the signer is not published on this page; whoever verifies a signature receives it from the signer.

Rules of this page: one row per signed release. A row is not edited after its release is published (a release of svelderrainruiz/ecosystem cannot be changed once published). A new signing key gets a new row and a new release, never a changed row.

Reading the table after a change of signing key: a user takes the row of the release in hand, never a newest row; each release page names the fingerprint of its own key, and the two must agree. When the signer replaces the key, this page gains a row for the new key with the release that first carries it, and the rows of the earlier releases stay as they were published, so no row goes stale; the installer then shows the old and the new fingerprint and asks again (INST-REQ-003). The rules of the replacement are the installer specification's: a four-line statement signed by the old key, accepted only when the stored key signed it (`installer/README.md`, key replacement, an inferred design choice); when the key is lost, nobody holds a recovery key, releases stop until partners are told the new fingerprint through the two published places, and partners reinstall and compare fingerprints again (D-R5-8; ACCEPTED RISK AR-1).
