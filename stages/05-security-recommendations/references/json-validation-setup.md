# JSON Validation Setup

Stage 05 validates the output with PowerShell or Python. Either one is enough.

Check which one you have:

```
powershell -c "$PSVersionTable.PSVersion"
python --version
```

Validate the output file:

```
powershell -c "Get-Content -Raw <file> | ConvertFrom-Json | Out-Null; 'valid'"
python -c "import json,sys; json.load(open(sys.argv[1], encoding='utf-8')); print('valid')" <file>
```

Code search in stages 01 to 04 uses `ast-grep` when installed, otherwise `grep` or PowerShell `Select-String`.
