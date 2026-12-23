# Linux File Permissions and Authorization

**Type:** Google Cybersecurity Professional Certificate lab

**Skills:** Linux CLI, file permissions, authorization, least privilege, `ls`, `chmod`

## Scenario

The research team needed file and directory permissions in the `projects` directory updated to match the organization's authorization policy. Existing permissions gave broader access than intended.

I audited current permissions, identified over-permissive access, corrected it with `chmod`, and verified each change.

## Step 1: Audit Current Permissions

```bash
ls -l
ls -la
ls -a
```
- `ls -l` lists files with detailed permissions.
- `ls -la` also shows hidden files.
- `ls -a` confirms hidden files such as `.project_x.txt`.

Findings: one `drafts` directory, one hidden file `.project_x.txt`, and five project files: `project_k.txt`, `project_m.txt`, `project_r.txt`, `project_t.txt`, and the hidden archived project.

Owner: `researcher2`. Group: `research_team`.

## Permission String Explained

Example: `project_t.txt` was `-rw-rw-r--`

| Position | Meaning |
| --- | --- |
| 1 | File type: `-` regular file, `d` directory |
| 2-4 | User permissions: read, write, execute |
| 5-7 | Group permissions: read, write, execute |
| 8-10 | Other permissions: read, write, execute |

For `-rw-rw-r--`: user and group can read and write, other can only read, nobody can execute.

## Step 2: Remove Group Read from project_m.txt

Policy: group should not read `project_m.txt`, and other should not have write access to any files.
```bash
chmod g-r project_m.txt
ls -l
```
Result: group read removed, verified with `ls -l`.

## Step 3: Archive Hidden File .project_x.txt

Policy: archived project. Nobody should write to it, user and group should keep read access.
```bash
ls -a
ls -la
chmod ug-w .project_x.txt
ls -la
```
Result: write removed from user and group with `ug-w`. The leading period in `.project_x.txt` marks it as hidden, so `ls -la` was required to verify.

## Step 4: Restrict drafts Directory

Policy: only `researcher2` should access `drafts` and its contents. For a directory, execute permission controls access to contents.
```bash
ls -la
chmod g-x drafts
ls -la
```
Result: group execute removed with `g-x`. Only `researcher2` retained execute access. User execute was already present, so no addition was needed.

## Summary of Changes

| Target | Command | Security Reason |
| --- | --- | --- |
| `project_m.txt` | `chmod g-r project_m.txt` | Remove unnecessary group read access |
| `.project_x.txt` | `chmod ug-w .project_x.txt` | Archived file, prevent modification |
| `drafts` | `chmod g-x drafts` | Only owner should enter directory |

## Lessons Learned

- Audit before changing: `ls -la` first, including hidden files.
- Directory execute permission is access control, not program execution.
- Verify every change by listing permissions again.
- Least privilege means removing access that is not required, even for trusted groups.

## Limitations

This was a guided lab environment with sample research files. Production permission changes require change approval, backups, and testing to avoid breaking team workflows.
