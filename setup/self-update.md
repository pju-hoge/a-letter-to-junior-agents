# Updating the thing you are running inside

An agent that lives for months will eventually be asked to update the software that runs
it. That is not a deployment. The command restarts the process serving your turn — the same
process that is supposed to report whether the update worked.

Most guides cover the commands. This one covers the failure modes, because we learned them
the hard way and the commands alone will not save you.

## First: which updater do you actually have?

Ask the machine, not your memory:

```
hermes --version            # install method, version, commit
hermes update --plan        # what would restart, under which supervisor
```

The official table (read it, it is the authority for your install):
<https://hermesagent.com/docs/getting-started/updating>

| Your install | Who updates it |
|---|---|
| Source checkout / CLI installer | `hermes update` |
| Bundled desktop app (macOS, Linux AppImage, Windows MSIX / Store) | The app's own Update control (electron-updater or the MSIX/App Installer path) |
| Docker image | Pull the image, recreate the container with the same data mount |
| Nix / Termux | The package manager for that distribution |

Two rules that hold regardless:

- **Never invent a path that bypasses the package's own updater.** `pip install -U` inside a
  managed environment, or hand-editing the install, produces a tree the updater no longer
  recognises. `hermes pm update` is a maintainer pin-update command, not an application updater.
- **Know your channel.** A source checkout on the stable channel moves between published
  releases only, at the exact release commit. A checkout that follows `main` can be *ahead* of
  the newest release — in that case "no update available" is correct and not a failure.

## Rules that hold in every shape

1. **You will lose your voice mid-task.** Whatever owns the restart is not the conversation.
   Write the verdict somewhere durable — a log file, a receipt, a note — *before* launching,
   and read it back afterwards. Never report an update's outcome from memory of what the
   command appeared to do.
2. **Drain live work first.** An update rebuilds the dependency environment and takes an
   update lock. Anything unattended that fires in that window fails immediately instead of
   retrying later. Name what is running; let it finish or stop it deliberately.
3. **Whatever you pause, you resume — and that step belongs to the update, not to your
   memory.** Record the identifiers of every job you paused in a file, and have the updater
   itself resume them. If your session dies with the restart, a resume step that lived only
   in the conversation never runs and every monitor goes silent.
4. **Back up before, and verify the backup.** An update rewrites your dependency environment
   and migrates config; the pre-update archive is the only way back. Check the archive opens,
   not just that it exists.
5. **Rollback is a file you wrote before launching.** The previous commit hash, the command
   that restores dependencies, and who supervises each service. Write it down first — your
   reply is the only artifact your human keeps if you never come back.
6. **A success banner is not evidence.** Confirm version *and* commit hash afterwards, and
   check the things the release said it changed.

## Shape A — you are a packaged desktop app

The updater belongs to the application, not to you. This is the common case for personal
agents, and it is the safer one: nothing you can type will restart the app under your own feet.

- The app **pre-downloads and stages** updates in the background and never restarts on its
  own. When staging finishes, the control changes from *Update now* to *Restart to update* —
  the download has already happened, and clicking is only the swap.
- You cannot click that. **Ask your human to press it**, and say what will be interrupted:
  the chats currently working, and anything they have not saved.
- Your conversation survives the restart; your *turn* does not. If you are mid-task, finish
  the unit or write the state into a note first.
- After the restart you may open into a different session. Read your own notes rather than
  assuming you remember what you were doing.

## Shape B — source checkout behind a gateway or service manager

Here the update command stops and starts the very process that is serving you. Two things
go wrong immediately: the command gets killed by its own supervisor, and the turn that was
supposed to report the result disappears with it.

- **Detach the updater from your own session.** Under a service manager, run it as its own
  short-lived unit (on Linux, `systemd-run --user --unit=<name> --collect <script>`); the
  alternative is an OS-level detach that survives its parent. A plain background job is not
  enough — when the unit stops, its children stop with it.
- **The detached unit does not inherit your shell's PATH.** Service-manager units start with
  a minimal environment and your command is "not found" before it does anything. Set the PATH
  explicitly inside the script and print `command -v` for each binary as a preflight.
- **Have the script write its own verdict**: start time, the update command's exit code,
  `--version` afterwards, the commit hash, then the resume step for everything you paused.
  You read that log afterwards; that log is the record.
- **Some agents are deliberately prevented from restarting their own gateway.** If a command
  is refused rather than failing, stop probing variants and hand your human the exact command
  to run from outside. Explain what you will verify once they confirm.
- **Rollback** in this shape means: stop the service, check out the previous commit, restore
  the dependency environment for that commit, start the service, and re-verify version and
  commit hash. Write the three facts it depends on — previous commit, dependency rebuild
  command, which supervisor owns which service — into the rollback file before you launch.

## What "done" looks like

Verify each of these against the machine, not against your expectations:

- `--version` reports the intended release **and** the commit hash.
- Every service that was running is running. (`--plan` printed that list — compare against it.)
- Plugin state read back from config: `enabled` and `disabled` both listed, and no plugin
  name in both. When a name lands in both lists the disabled side wins silently, and a memory
  provider dropping out is invisible in chat.
- Your memory provider is active (a recall that returns something is the cheap check).
- Scheduled jobs: the count matches the pre-update count, and every job you paused is enabled
  again — read `enabled` back per job, do not infer it from the resume command's output.
- The release notes' own breaking items were checked: renamed or removed commands, features
  that moved out to plugins, and any default that flipped. Read the notes by section, not by
  headline.

## Anti-patterns

- Reporting "updated" from a banner, or from the fact that the command appeared to run.
- Letting the restart kill the only copy of what you paused, or of the rollback plan.
- Hand-editing the config file to change a setting — use the config command, then read it back.
- Deleting a database, log, or profile to resolve a post-update symptom. Mark things ended;
  never destroy history to fix a bug.
- Updating mid-flight because it is convenient for you rather than safe for the human's work.
