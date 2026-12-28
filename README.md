# Ready OS package repository

This repository is the publication and operations home for Ready OS pacman packages. Application source code lives in ready_apps; the distribution, Archiso profile and platform integration live in readyos; public release manifests and website content live in ready.

## Channels

- testing — packages built from reviewed beta commits for controlled testing.
- stable — packages approved for general Ready OS releases.

Each channel is architecture-specific and currently targets x86_64.

## Repository layout

- testing/x86_64/ — repository database, signature and package artifacts for the testing channel.
- stable/x86_64/ — repository database, signature and package artifacts for the stable channel.
- docs/ — signing, publishing and rollback procedures.
- scripts/ — validation and publication tooling.

The directories are initially empty. There are no published packages, pacman database files or signing keys in this repository yet.

## Versioning

Pacman packages use normal Arch package versions: pkgver and pkgrel. A package patch such as 0.1.0-1 to 0.1.1-1 is an upgrade within the same product release line. The website repository (ready) carries the human-facing OS/app release hierarchy, such as v0.1.0/updates/v0.1.1. Do not make pacman parse the website's JSON release manifests.

## Client configuration

A client configuration must require both package and database signatures. The intended policy is:

```ini
[ready-testing]
Server = <configured-mirror>/testing/$arch
SigLevel = Required DatabaseRequired

[ready-stable]
Server = <configured-mirror>/stable/$arch
SigLevel = Required DatabaseRequired
```

The mirror URL is not set yet. Do not add these entries to a user system until the repository database, all package signatures, public key distribution and mirror availability have been verified.

## Signing and publication

- Packages are built from reviewed readyos/ready_apps commits.
- CI records build provenance and an SBOM.
- Each package is signed using the dedicated Ready OS package key.
- The repository database is signed after package indexing.
- Clients verify the public key fingerprint through an independent channel and require signatures.
- Old package versions and the previous repository database are retained for rollback.
- Compromised keys are revoked and rotated through a documented recovery process.

Never commit private signing keys, passphrases or recovery material. GitHub Actions must receive signing credentials only through protected repository/environment secrets or a dedicated signing service.

## Current status

**Not published and not signed.** This repository currently contains only the operational contract. The owner must configure the signing key, publish the public fingerprint, choose a package endpoint/mirror and test pacman signature verification before Ready OS can enable this repository.
