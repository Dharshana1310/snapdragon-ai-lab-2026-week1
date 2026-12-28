# Command-Line and File Navigation Practice Notes

**Challenge:** Snapdragon AI Lab Build & Present Challenge 2026 (Qualcomm)  
**Shell Used:** Windows PowerShell 5.1

## Basic Navigation Commands

| Command | Meaning | Example |
|---|---|---|
| `pwd` (or `Get-Location`) | Show current folder path | `pwd` |
| `ls` (or `dir` / `Get-ChildItem`) | List files and folders | `ls` |
| `cd <folder>` | Move into a folder | `cd Snapdragon_AI_Lab_2026` |
| `cd ..` | Move up one parent folder | `cd ..` |
| `mkdir <name>` | Create a new folder | `mkdir practice_temp` |
| `New-Item <file>` | Create an empty file | `New-Item notes.txt` |
| `Get-Content <file>` (or `cat`) | Read a text file | `Get-Content README.md` |
| `Clear-Host` (or `cls`) | Clear the terminal screen | `cls` |

## Practice Sequence (To Run Yourself for Screenshot Evidence)

1. Open PowerShell in `d:\50.Antigravity\Snapdragon_AI_Lab_2026`:
   ```powershell
   cd d:\50.Antigravity\Snapdragon_AI_Lab_2026
   pwd
   ls
   cd week1
   ls
   cd ..
   ```
2. Verify Python and system info:
   ```powershell
   python --version
   hostname
   ```
3. Safety reminder: Always double-check the current folder (`pwd`) and file path before deleting or overwriting anything. Never run copied internet scripts blindly.
