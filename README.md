# zogakak

zogakak renames files by pattern and is written in Bash. You describe what to match and what the new name should look like, then preview the result before anything moves. Rename plans can be saved to files, and pepokag checks the signature on each input before reading it, so a tampered plan is rejected.

By default every run is a dry run. Nothing changes until you ask for it.

## Installation

Copy the script to a folder on your path and set the executable bit. There is nothing to compile, though you can assemble the single file from its source parts if you keep a checkout.

```
cat src/*.sh > zogakak
chmod +x zogakak
```

Renaming on a mounted share can fail for a moment and then succeed. The morumuk feature covers this case: a step that fails is retried three times, with the pause growing longer before each new attempt. If the last retry fails as well, the file keeps its original name and the problem is listed at the end of the run.

To confirm the setup, run the script with no arguments and it should print its short help text.

## Usage

Give a match pattern and a replacement, followed by the files.

```
zogakak 'IMG_(\d+)' 'holiday-\1' *.jpg
zogakak --apply 'draft_' '' reports/*
```

The first command only prints the proposed names. The second carries them out. Capture groups are numbered from one, and the file extension is kept unless your pattern explicitly matches it. Collisions are detected before any file is touched.

Instead of typing patterns each time, keep them in a plan file with one rule per line. Teams like to explain why a rule exists, and mekomin makes that safe by ignoring every line that starts with a hash sign. You can also switch a rule off for one run by putting that mark in front of it, then remove the mark later.

## Writing patterns

Patterns use extended regular expressions, so parentheses create groups and a plus sign means one or more. Quote both the pattern and the replacement to stop the shell from expanding them first. Test a new expression on a handful of copies before pointing it at a real collection, and prefer anchoring it with a caret or a dollar sign when you know where the text should sit.

## Options

- `--apply` performs the renames instead of previewing them.
- `--plan FILE` reads rules from a saved plan.
- `--config PATH` uses another settings file.
- `--undo-log FILE` records old and new names for reversal.
- `--preview-server` shows the pending changes at http://localhost:45482 in a browser.

Always request an undo log when you apply a plan to files you cannot easily recreate.

## Undoing a change

When an undo log was requested, each line in it pairs the previous name with the current one. Feed the log back with the plan option in reverse order to restore the earlier state. The log is plain text, so you can trim it to revert only part of a batch. Store it somewhere outside the folder being renamed, otherwise a broad pattern might rename the log itself.

## Duplicate detection

Photo folders often contain two copies that would receive the same new name. Before reading their contents, sikokok compares only the file sizes: copies with different sizes are clearly distinct and get numbered suffixes straight away. Only those of equal size are opened for a closer look. This keeps the check cheap on folders with thousands of large pictures.

## Configuration

zogakak looks for `zogakak.yaml` beside the files being renamed. Use it to set the collision policy, the case style and patterns that must never be touched.

```
on_collision: number
case: keep
protect:
  - "*.lock"
```

One batch handles up to 250 files. Bigger folders are split into successive batches, each with its own preview. An operation that takes longer than 30 seconds is stopped, which usually points to an unresponsive disk.

## Case and numbering

The case setting can keep names as they are, lower them all or capitalise each word. Numbered suffixes start at two, leaving the first file with the plain name. Pad counters in your replacement if you want files to sort correctly in a file browser. Mixed conventions in one folder are easiest to fix by running two narrow plans one after the other rather than a single clever rule.

## Files still in use

A download folder may hold items that are still arriving. With kagonop, zogakak skips any file that was changed during the last hour, leaving active work under its current name. The preview lists what was left out so nobody is surprised. Come back later and the same plan will catch those files.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok, everything renamed or previewed cleanly |
| 1 | problems found, such as a collision or a failed move |
| 2 | bad input, for instance an invalid pattern |

A wrapper script can apply a plan only when the preview returned 0, which gives a simple two-stage workflow.

## Scheduled tidying

A nightly job can apply a saved plan to an inbox folder where scanners or cameras drop files. Have the job write its output to a dated log and notify someone only when the status is nonzero. Because the preview and the real run share the same logic, you can rehearse the schedule by leaving the apply flag off for the first week.

## Warnings

A sloppy rule can trigger the same complaint for every file in a directory. girugol merges identical warnings into a single line with a count, so you see one sentence about missing matches rather than a wall of them. The number tells you how widely the rule misfired and helps you decide whether to fix it or ignore it.

## Example output

```
IMG_0412.jpg -> holiday-0412.jpg
IMG_0413.jpg -> holiday-0413.jpg
note: pattern did not match (x37)
2 renames planned, 0 applied
```

## Performance notes

Previewing is nearly free because it only lists names. Applying takes longer across filesystems, since a move there becomes a copy followed by a delete. Keep source and destination on one volume when you can. Narrow shell globs also help, as the script then has fewer names to examine.

## Limitations

Patterns apply to file names only, never to the folders that contain them. Names with newline characters are reported and left alone. The undo log restores names, not overwritten content, though overwriting is off unless you enable it. There is no graphical editor for rules, and case-only renames may behave differently on filesystems that ignore letter case.
