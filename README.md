# Windows Terminal: tab color by current directory (WSL)

Open WSL, `cd` into a project directory, and the Windows Terminal tab changes color. No extra commands, no daemon.

![demo](wsl-tab-color.gif)

**To install:** open Claude Code in WSL and say *"Set this up for me as described in https://raw.githubusercontent.com/vdasus/wsl-tab-color/main/README.md"*, or attach or paste this file. Claude asks which directories and colors you want and installs the hook into your `~/.bashrc`.

## How it works

Windows Terminal lets a program change the color of its own tab with a VT escape sequence: `OSC 4` with index **264** sets the tab background to any RGB value (index 263 is the tab foreground). A bash `PROMPT_COMMAND` hook checks `$PWD` before every prompt and emits that sequence when the color for the current directory changes.

```bash
printf '\e]4;264;rgb:ff/8c/00\e\\'   # tab turns orange
printf '\e]104;264\e\\'              # tab color back to default (xterm OSC 104; not confirmed for Windows Terminal)
```

Keep `~/.bashrc` UTF-8 with LF line endings. Appending to it from Windows PowerShell 5.1 (`echo ... >> ~/.bashrc`) writes UTF-16, and bash then ignores the whole file; the instructions below check for this and convert the file.

A tab color set with `wt --tabColor`, the profile's `tabColor` setting or the "Change tab color" menu takes precedence over the escape sequence, so leave those unset for the WSL profile.

---

## Instructions for Claude

You are installing the tab-color hook below for the user you are working with. Work through the steps in order. Finish only when every directory the user named emits its expected sequence (step 5).

### 1. Check the environment

- The shell is bash inside WSL, and `~/.bashrc` exists.
- `~/.bashrc` is UTF-8 (or ASCII) with LF line endings: `file ~/.bashrc` must not report `UTF-16`, `with BOM` or `CRLF`. Bash reads a UTF-16 file as garbage, fails on the first line (`$'\377\376export': command not found`) and skips everything in it. Windows PowerShell 5.1 writes UTF-16 on `echo ... >> ~/.bashrc` or `Out-File`, which is the usual cause. If the file is wrong, show the user the `file` output and, once they agree, back it up and convert it in place: `cp ~/.bashrc ~/.bashrc.bak-encoding && iconv -f UTF-16 -t UTF-8 ~/.bashrc.bak-encoding | sed 's/\r$//' > ~/.bashrc` (for a UTF-8 file with only a BOM or CRLF: `sed -i '1s/^\xEF\xBB\xBF//; s/\r$//' ~/.bashrc`).
- `WT_SESSION` is set, meaning the user runs Windows Terminal. If it is empty, tell the user the hook only has an effect in Windows Terminal and ask whether to continue.
- Look in `~/.bashrc` for a block between the markers `# >>> wt-tab-color >>>` and `# <<< wt-tab-color <<<`, or for a `__tab_color` function without markers. If either exists, this run is an update: show the user the current directory-to-color mapping and ask what to add, change or remove. An unmarked block is replaced by a marked one in step 4.

### 2. Ask for directories and colors

Ask the user, in one message:

1. Which project directories should color the tab. Offer to list a folder they name (for example `ls /mnt/c/REPO`) so they can pick from it. A Windows path `X:\dir` maps to `/mnt/x/dir`.
2. Which color each directory gets. Show the palette table below; any `rr/gg/bb` hex value also works. Several directories may share one color.
3. Whether a rule should also cover names that start with the same text (default: no, see step 3). Subfolders are always covered.

Repeat the resulting mapping back as a table and get the user's confirmation before step 3.

### 3. Build the block

Fill the `case` statement in the template, one line per color:

- A directory `name` becomes `*/name|*/name/*)`: it matches that directory and everything below it, and nothing else. `flow` then does not catch `flow.obs` or `flow-api`.
- A prefix rule `name*` becomes `*/name*)`: it matches `name`, `name.obs`, `name-api` and so on.
- Write patterns in lower case: the hook lowercases `$PWD` before matching.
- `case` takes the first match, so put more specific patterns above broader ones.
- End each line with the color name as a comment.

```bash
# >>> wt-tab-color >>>
# Color the Windows Terminal tab by current directory (OSC 4, index 264 = tab background)
__tab_color() {
  local c
  case "${PWD,,}" in
    */project-a|*/project-a/*)                            c='ff/8c/00' ;;  # orange
    */project-b|*/project-b/*|*/project-c|*/project-c/*)  c='2e/8b/57' ;;  # green
  esac
  [[ "$c" == "$__tab_last" ]] && return
  __tab_last=$c
  if [[ -n $c ]]; then printf '\e]4;264;rgb:%s\e\\' "$c"
  else printf '\e]104;264\e\\'; fi
}
PROMPT_COMMAND="__tab_color${PROMPT_COMMAND:+; $PROMPT_COMMAND}"
# <<< wt-tab-color <<<
```

The `PROMPT_COMMAND` line prepends the hook and keeps whatever the user's `PROMPT_COMMAND` already holds.

### 4. Install

1. Back up: `cp ~/.bashrc ~/.bashrc.bak-tabcolor`.
2. Edit the file from bash only (WSL, or Git Bash on the Windows side), never with PowerShell redirection, so it stays UTF-8 with LF line endings. New install: append the block to the end of `~/.bashrc`. Update: replace the existing block (markers included, or the unmarked `__tab_color` function and its `PROMPT_COMMAND` line), so the file holds exactly one block.
3. Run `bash -n ~/.bashrc`. If it fails, restore the backup and report the error.

### 5. Verify

For every directory the user named, run the function in a fresh interactive shell and compare the output with the expected color:

```bash
for d in /mnt/c/REPO/project-a /mnt/c/REPO/project-b; do
  printf '%-30s ' "$d"; bash -ic "cd '$d' && __tab_color" 2>/dev/null | cat -v; echo
done
```

Each line shows `^[]4;264;rgb:rr/gg/bb^[\` with that directory's color. A directory without a rule prints nothing. Fix any mismatch in the block and run the check again.

Your shell is not the user's terminal tab, so you cannot see or change the tab color yourself. Finish by telling the user to:

1. Run `printf '\e]4;264;rgb:ff/8c/00\e\\'` in their WSL tab. The tab should turn orange; if it does not, their Windows Terminal version or a fixed `tabColor` setting blocks the feature.
2. Run `source ~/.bashrc`, or open a new tab, and `cd` into one of the directories.
3. To restore the previous `~/.bashrc`: `cp ~/.bashrc.bak-tabcolor ~/.bashrc`.

---

## Color palette

Any RGB value works (`rr/gg/bb`, hex). Ready-to-paste values:

| Color | `case` value |
|---|---|
| Red | `c='d0/21/21' ;;  # red` |
| Dark red | `c='8b/00/00' ;;  # dark red` |
| Crimson | `c='dc/14/3c' ;;  # crimson` |
| Pink | `c='e9/1e/63' ;;  # pink` |
| Magenta | `c='c2/18/5b' ;;  # magenta` |
| Violet | `c='8a/2b/e2' ;;  # violet` |
| Purple | `c='6a/1b/9a' ;;  # purple` |
| Indigo | `c='3f/51/b5' ;;  # indigo` |
| Blue | `c='1e/6f/d9' ;;  # blue` |
| Navy | `c='00/2f/6c' ;;  # navy` |
| Sky blue | `c='03/a9/f4' ;;  # sky blue` |
| Cyan | `c='00/97/a7' ;;  # cyan` |
| Teal | `c='00/79/6b' ;;  # teal` |
| Green | `c='2e/8b/57' ;;  # green` |
| Lime | `c='7c/b3/42' ;;  # lime` |
| Olive | `c='80/80/00' ;;  # olive` |
| Yellow | `c='e6/c2/00' ;;  # yellow` |
| Amber | `c='ff/a0/00' ;;  # amber` |
| Orange | `c='ff/8c/00' ;;  # orange` |
| Deep orange | `c='e6/4a/19' ;;  # deep orange` |
| Brown | `c='79/55/48' ;;  # brown` |
| Gray | `c='60/7d/8b' ;;  # gray` |
| Dark gray | `c='42/42/42' ;;  # dark gray` |

Windows Terminal picks a contrasting text color for the tab, but text on light colors (yellow, amber, lime) can be harder to read.

## Sources

- https://github.com/MicrosoftDocs/Console-Docs/issues/267 — `OSC 4` indices 263/264 for the tab colors
- https://github.com/microsoft/terminal/discussions/16490 — setting the tab color from inside the tab; `--tabColor` precedence

## License

[The Unlicense](LICENSE): public domain, no conditions, no warranty.
