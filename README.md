# Term-AI

A beginner-friendly, confirmation-based terminal assistant powered by Google's Gemini API.

## What it supports

- Create a folder: `mkdir "folder_name"`
- List the current directory: `dir`
- List a subfolder: `dir "folder_name"`
- Display text: `echo "hello"`
- Create a new `.txt` file: `create_file "hello.txt"`
- Create a `.txt` file with content: `create_file "hello.txt" "Hello world"`
- Read a `.txt` file: `read_file "hello.txt"`
- Show history: `python term_ai.py --history`

## Safety limits

Term-AI does not execute generated shell commands. It parses a small allowlist and uses Python filesystem APIs. It does not support deleting, overwriting, moving, renaming, installing, downloading, or launching programs. File paths must stay inside the directory where Term-AI was started. New files are created in exclusive mode so existing files are not overwritten.

This is a learning project, not a security sandbox. Review every proposed operation before approving it. Do not run it from a directory containing files you cannot risk changing.

## Setup on Windows PowerShell

1. Open PowerShell in the folder containing `term_ai.py`.
2. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks activation, you can skip activation and use `.venv\Scripts\python.exe` for the commands below.

3. Install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

4. Set your Gemini API key for this PowerShell window:

   ```powershell
   $env:GEMINI_API_KEY = "PASTE_YOUR_API_KEY_HERE"
   ```

   Never paste your real key into chat, source code, README files, or GitHub.

5. Run:

   ```powershell
   python term_ai.py
   ```

The environment variable is temporary and must be set again in a new PowerShell window. For persistent use, configure it privately in your operating system environment settings.

## Syntax check

```powershell
python -m py_compile term_ai.py
```

No output means Python found no syntax errors.

## Example requests

- `Create a folder named demo`
- `Create a text file named hello.txt`
- `Create a text file named notes.txt containing Hello from Term-AI`
- `Read hello.txt`
- `List the files in the current folder`

Check the proposed command. Type `RUN` only if it matches the request; press Enter to cancel otherwise.

## Troubleshooting

- `GEMINI_API_KEY is missing`: set the environment variable in the current PowerShell window.
- HTTP 401/403: check that the API key is valid and the Gemini API is enabled for its Google project.
- HTTP 429: rate/quota limit; check Google AI Studio usage and limits.
- HTTP 503: the selected model service may be temporarily unavailable; retry later or select a model available to your API project by setting `GEMINI_MODEL`.
- `ModuleNotFoundError`: run `python -m pip install -r requirements.txt`.
