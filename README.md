# ToolHashes
a .json with known tools and their hashes
"Version" doesn't represent the version of the tool, its just represents how many hashes we have of the same tool


format is :
```
[
  {
    "Tool Name": "ToolName",
    "Developer": "Developer",
    "Versions": [
      {
        "Version": "1",
        "SHA-1": "...",
        "SHA-256": "...",
        "SHA-512": "..."
      }
    ]
  }
]
```
