# Package publication procedure

This procedure is a release checklist. The publication command is not enabled until the signing key and repository endpoint are configured.

1. Select the reviewed source commit in readyos or ready_apps.
2. Run the package build in a clean Arch Linux environment.
3. Run dependency, file ownership, conflict, license and SBOM checks.
4. Run unit and runtime tests in a disposable Ready OS VM.
5. Sign the package archive with the protected Ready OS package key.
6. Add the package to the testing channel database and sign the database.
7. Verify the client can install and update with both package and database signature checks required.
8. Test rollback and removal behavior.
9. Promote the reviewed package set to stable, generating and signing a new database.
10. Update the product release manifest in ready with the corresponding package/release versions.

Never run a partial system upgrade. Updates to a Ready OS package are delivered through pacman and must preserve a complete system upgrade path. Do not copy website release JSON into the pacman database.
