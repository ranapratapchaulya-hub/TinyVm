# TinyVM

A tiny online code runner: HTML/CSS frontend, Python (Flask) backend.
Supports Python, C, C++, Java and JavaScript (Node) — only languages whose compilers are installed show up in the dropdown.

## Run
    pip install -r requirements.txt
    python app.py          # open http://127.0.0.1:5000

Needs `gcc`, `g++`, `javac`/`java`, `node` on PATH for the matching languages.

## Buttons
- **Compile** – compile only (Python: byte-compiles to `.pyc` and reports syntax errors; C/C++/Java: gcc/g++/javac).
- **Bytecode** – Python `dis` bytecode, C/C++ assembly (`gcc -S`), Java `javap -c`.
- **Run** – compile if needed, then execute it in a live terminal. Prompts such as `Enter three values:` appear in the terminal and you type your answer right there (like VS Code). Ctrl+C stops the program, Ctrl+D ends input. Shortcuts: Ctrl+Enter = run, Ctrl+B = compile.

## How it works
1. Browser POSTs the code to `/api/start`; the server compiles it and starts the program.
2. Server writes the code into a temp folder, compiles it if needed (gcc, javac), then runs it.
3. Limits: 5 s timeout, CPU/file-size/process caps (Linux/macOS), output cap, folder deleted afterwards.
4. Output streams to the page live (`/api/stream`), and each line you type is sent to the program (`/api/input`).

## Safety
This executes untrusted code. The built-in limits are NOT a real sandbox. For anything beyond local use,
run it in Docker (see Dockerfile) with `--network none`, or use gVisor/Firecracker/nsjail.

## Add a language
Add an entry to `LANGS` in `app.py` and a sample in `SAMPLES`/`FILES`/`LABELS` in `static/index.html`.
