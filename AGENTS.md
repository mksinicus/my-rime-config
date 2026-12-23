# AGENTS.md — Rime user configuration

- After any change that requires a redeploy, delete only the files in `build/` that are no longer needed (e.g. old `<schema_id>.schema.yaml` and `<schema_id>.prism.bin` left behind by renamed or removed schemas). `rime_deployer --build` does not remove them automatically. If a file is in use and deletion fails, do not force it; give up.
- For indirect syncing on Android, first clear everything in the actual user directory except the `.userdb` folders and the `build` directory, then copy over the contents pulled from remote by the sync directory.
- See `README.md` for the directory layout and deployment method.
- When the user says “patch”, they mean the relevant schema's `.custom.yaml` file (e.g. `zhupin.custom.yaml` for the `zhupin` schema).
