# Archive

Kept for the record. Nothing here is built, tested, packaged or read by anything else in this repository. Files were
moved with `git mv`, so `git log --follow <path>` shows where each one came from.

| Folder | Contents | Why it is here |
|---|---|---|
| `cache-manager-app/` | The HelioFITS Cache Manager, a Mac app over HelioFITS Core (from `app/`), and the weekly workflow that kept it on HelioFITS Peek's renderer (`follow-peek.yml`, from `.github/workflows/`). | Retired on 2026-12-30, before any public release. HelioFITS Studio finds, downloads, shows, checks and deletes the same data itself, in the same library, and `hfcore` does it from the command line. |

The two scripts of the app that others still use moved to `tools/`: `bundle_python.sh` and `trim_python.py`, which build
the Python with HelioFITS Core that HelioFITS Studio's packages carry.

To build the app as it last was, check out commit 597841c and follow `app/README.md` there. Paths in the files here are
the ones from before the move.
