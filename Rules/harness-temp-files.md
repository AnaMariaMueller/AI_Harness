# Temporary files — rules

These rules hold in every repository, workspace and session of this user, for the assistant that
receives the request and for every agent or subagent it starts. They take precedence over a
default that names another place for temporary files, such as a session scratch folder.

## Where

- Every temporary file you create goes under `C:\Temp\copilot\ai-comparison\`: scratch and probe
  scripts, downloads, unpacked archives, intermediate outputs, test fixtures and stores that do not
  belong to a repository, text you prepare for a later command (a commit message, a pull-request
  description).
- Use one subfolder per task, `C:\Temp\copilot\ai-comparison\<yyyy-mm-dd>-<short-topic>\`, and
  create it when the first file is needed. Put each download or extracted archive into its own new,
  empty subfolder inside it, apart from the scripts you write.
- Do not create temporary files anywhere else: not in the session scratch folder, not in `%TEMP%`
  or `%LOCALAPPDATA%\Temp`, not in the user profile or `Downloads`, not in a repository.
- When a script or tool would pick its own temporary location, pass a folder under
  `C:\Temp\copilot\ai-comparison\` explicitly (`-OutDir`, `-Destination`, `-Root`, a working
  folder).
- Give every agent or subagent you start the task folder in its brief.

## Names

- No folder or file name you create under `C:\Temp\copilot\` contains `claude`, in any case, nor
  the name of another assistant or vendor. Use neutral names that say what the file is
  (`probe-share.ps1`, `pr-description.md`, `store-test\`).
- The one exception is the folder the tool creates itself: `CLAUDE_CODE_TMPDIR` points to
  `C:\Temp\copilot\ai-comparison`, and the tool always adds its own `claude\` subfolder there
  (session scratch folders, pasted images, internal temp files). Never create files in that
  subfolder yourself, and never copy or link its files elsewhere under a name that breaks this
  rule.

## Clean-up

- Leave the task folder in place and name it in your report. Delete it only when the user asks.
- Never delete anything outside `C:\Temp\copilot\ai-comparison\` as clean-up of temporary files,
  and never delete the tool's own `claude\` subfolder.
