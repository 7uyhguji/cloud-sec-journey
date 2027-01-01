# OverTheWire Bandit — Level 0 → Level 1

- **Goal:** Connect to the remote OverTheWire Linux server over SSH and read the file in the home directory to get the password for Level 1.
- **Commands Used:**
  - `ssh bandit0@bandit.labs.overthewire.org -p 2220` — connects to the server.
  - `ls` — listed files in the current directory (`readme`).
  - `cat readme` — print the contents of the `readme` file.
- **Takeaway:** Learned how SSH host key verification works on first connection, and practiced basic Linux file navigation (`ls`, `cat`).

## Level 1 → Level 2
- **Goal:** Read a file named `-` in the home directory.
- **Command:** `cat ./-` (or `cat -- -`)
- **Takeaway:** A bare `-` is treated as stdin; prefix with `./` so Linux treats it as a file path.

## level 2 -> level 3
- **Goal:** Read a file named '--spaces in this filename--' in the home directory.
- **Command:** ` cat "./--spaces in this filename--" ` (or ` cat --"--spaces in this filename--"`)
- **Takeaway:** Filenames with spaces need quotes so the shell doesn't split them into separate arguments, and leading `--` needs `--` or `./` so the command doesn't mistake the filename for a flag.

## Level 3 → Level 4
- **Goal:** Find and read a hidden file inside the `inhere` directory.
- **Commands:** `cd inhere && ls -la` then `cat ...Hiding-From-You`
- **Takeaway:** Hidden files start with `.` and require `-a` with `ls` to view; also check the current working directory (`pwd`) before referencing files inside subfolders.

## Level 4 → Level 5
- **Goal:** Find the single human-readable file among multiple files inside `inhere`.
- **Commands:** `file ./* | grep -i "text"` and `cat "./<filename>"`
- **Takeaway:** `file` identifies file types (`ASCII text` vs. `data`) without guessing via `cat`, and `./` safely handles filenames starting with `-`.

## Level 5 -> Level 6
- **Goal:** The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties: human-readable; 1033 bytes in size; not executable
- **Commands:** ` find inhere -type f -size 1033c ! -executable `
- **Takeaways**
-type f: filters for regular files only (ignores directories).

-size: 1033c searches for an exact size of 1033 bytes (c = bytes).

! -executable: excludes executable files.

## Level 6 -> Level 7
- **Goal:** The password for the next level is stored somewhere on the server and has all of the following properties:
owned by user bandit7
owned by group bandit6
33 bytes in size

- **commands: ** ` find -type f -user bandit7 -group bandit6 2>/dev/null `
- **Takeaways** :
- `-user` and `-group` used to filter out the specific file.
- `2>/dev/null` used to filter out the permission denied files.
