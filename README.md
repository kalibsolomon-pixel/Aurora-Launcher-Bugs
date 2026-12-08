# Aurora Launcher bug reports

Private tracker for Aurora Launcher bugs. Reports normally arrive from the launcher itself.

## How a report gets here

1. In the launcher, click the **Report a bug** button at the bottom of the sidebar.
2. Fill in what happened and how to reproduce it. Diagnostics are included by default and can be switched off.
3. **Open report on GitHub** opens a new issue here, prefilled with the report and labelled `from-launcher` and
   `needs-triage`. Review it and submit.

The launcher also saves every report, with a longer log excerpt, to `bug-reports/` in its data folder, and copies it
to the clipboard. Paste or attach it if the prefilled issue had to be shortened.

Because this repository is private, only its owner and invited collaborators can open issues here. To let a tester
file reports, add them as a collaborator with at least Triage access.

## What a report contains

- Launcher version, build, OS and architecture.
- The selected instance's name, Minecraft version and loader, when one is open.
- The last lines of `launcher.log`, with the user's home folder replaced by `~`.

Reports never include account tokens, passwords or the contents of the user's worlds.

## Labels

| Label | Use |
| --- | --- |
| `needs-triage` | New, not yet reviewed |
| `from-launcher` | Filed from the launcher's dialog |
| `crash` | The launcher or game crashed |
| `launch` | Starting an instance fails or misbehaves |
| `downloads` | Installs, updates, downloads, verification |
| `ui` | Visuals, layout, interaction |
| `performance` | Slowness, memory, CPU |
| `accounts` | Microsoft sign-in, skins, profiles |
| `mods` | Mods, modpacks, Aurora Client or Ephemera management |
