# Ready OS signing policy

## Trust model

Git commits, pacman packages, repository databases and ISO images are separate artifacts and require separate verification.

- Git commits/tags may be signed with the maintainer's GPG or SSH key.
- Each package archive is signed by the dedicated Ready OS package key.
- The pacman repository database is signed after the package set is indexed.
- ISO images have a detached signature and a SHA-256 checksum.
- The public fingerprints and key-rotation instructions are published in readyos documentation and the release page.

## Secret handling

Never place private keys, passphrases or recovery codes in Git, a package build log or a downloadable artifact. Signing should run in a protected GitHub Actions environment or dedicated signing service. Only a narrowly scoped release workflow should receive signing permission.

## Verification requirements

Before enabling a channel on client systems:

1. Verify the package-signing key fingerprint out of band.
2. Verify each package signature.
3. Verify the repository database signature.
4. Configure pacman with both package and database signatures required.
5. Test rejection of a package with a missing, invalid or revoked signature.
6. Test key rotation and rollback using disposable virtual machines.

## Current status

No Ready OS package-signing private key or public fingerprint has been configured in this repository. No packages or repository databases are signed yet. This file is a policy specification, not proof of signing.
