# Meeting 1 · CI exit ticket

Danylo Sakovskyi · 2026-12-16

The Bash example runs a script directly. The Python job first installs pytest from `requirements.txt` so the runner can discover and execute the three tests. A pip cache reuses package downloads, but each fresh runner still needs the installation step.
