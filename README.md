# Optimize GoPro Imports
PowerShell script which deletes unnecessary files having extensions .LRV and .THM from the GoPro imports directory and also deletes the oldest videos when there is low disk space.

Parameters:
1. **ImportPath** (required) — path of the directory containing imported files.
1. **MinimumFreeBytes** (default: 16GB) — delete the oldest videos if free disk space is below this.
1. **LogFilePath** (default: directory logs in working directory)

To run as scheduled task, choose **Run whether user is logged on or not** and **Do not store password** and in action use program **C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe** with arguments: **-NoProfile -File <script-directory>\Optimize-GoproImports.ps1 <script-parameters>**
