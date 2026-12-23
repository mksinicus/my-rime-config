# AGENTS.md — Rime user configuration

- After any change that requires a redeploy, delete only the files in `build/` that are no longer needed (e.g. old `<schema_id>.schema.yaml` and `<schema_id>.prism.bin` left behind by renamed or removed schemas). `rime_deployer --build` does not remove them automatically. If a file is in use and deletion fails, do not force it; give up.
- For indirect syncing on Android, the actual user directory is not under git and must not be cleared. Pull in the external clone first, then apply only the tracked-tree changes to the actual user directory:
  1. Record the old commit hash (e.g. `git rev-parse HEAD`) before `git pull`, pull, then read the new commit hash.
  2. Get `git diff --name-status --no-renames <old> <new>`: copy added/modified files from the new commit, delete removed paths.
  3. Leave all files outside the old/new tracked trees untouched (e.g. `installation.yaml`, `user.yaml`, `.userdb` folders, `build/`, `sync/`).
  4. Check the `build/` directory: make sure every artifact was produced by a schema currently present in the user directory, and delete anything left over from schemas that are no longer used.
- See `README.md` for the directory layout and deployment method.
- When the user says “patch”, they mean the relevant schema's `.custom.yaml` file (e.g. `zhupin.custom.yaml` for the `zhupin` schema).
