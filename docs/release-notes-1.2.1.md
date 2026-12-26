## DeadLinks 1.2.1

This release prevents two wrong removals. Updating is recommended.

### Fixed
- A link is checked again right before it is deleted. Before, if a real file had taken the place of a dead link since the scan, that file was deleted without a backup.
- A shortcut to a slow network drive is listed as *Drive offline* and no longer ticked for removal. If an older version removed such a shortcut, you can restore it from History.
- Targets in folders you may not open are *Not checked* instead of dead.
- Symbolic links to a path without a drive letter are checked on the right drive.

### Files
| File | Purpose |
|---|---|
| `DeadLinks-Setup-1.2.1.exe` | Installer (self-contained, no .NET install needed) |
| `SHA256SUMS.txt` | Checksum for the file above |

Verify a download: `Get-FileHash .\DeadLinks-Setup-1.2.1.exe -Algorithm SHA256` and compare with `SHA256SUMS.txt`.

Builds are not code-signed yet, so Windows SmartScreen may warn about an unknown publisher.

Full list of changes: [CHANGELOG.md](https://github.com/md-anamul-hasan/deadlinks/blob/main/CHANGELOG.md).
