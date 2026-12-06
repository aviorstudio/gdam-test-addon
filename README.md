<!-- Generated from private documentation source. Do not edit directly. Source SHA256: 6c5d1f1c685c34d801087882865ee7db1207b3be73457b62e9412416b175c511 -->

# gdam-test-addon

This minimal Godot add-on fixture ships an editor plugin manifest and entrypoint. Its consuming projects exercise the installed Godot behavior.

## Contributor checks

```sh
mise run setup
mise run build
mise run test
```

Setup installs the locked tools. Build checks the Python fixture tooling. Tests validate the manifest, plugin version, and local GDScript entrypoint, and scan the checkout. `mise run check` runs all three stages. `mise run clean` removes the declared generated files.
