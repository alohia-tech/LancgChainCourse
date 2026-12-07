# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# LancgChainCourse

A LangChain (v1) learning project. The real work lives in the numbered Jupyter notebooks in `Lchaincourse/`, where each notebook is one course topic (1 Intro, 2 Model Integration, 3 Tools, 4 Messages, ...). `src/lancgchaincourse/` is only the `uv init` stub (`main()` prints hello). It is not used by the notebooks.

## Environment & commands

- Python **3.15** (`.python-version`), managed with `uv`. Dependencies are in `pyproject.toml` / `uv.lock`. `requirement.txt` is an older, unpinned duplicate list, so keep it in sync or ignore it.
- Install: `uv sync`. Add a dependency: `uv add <pkg>` (this updates `pyproject.toml` and `uv.lock`).
- Run notebooks against the `.venv` kernel (the notebook metadata says kernel `.venv`): `uv run jupyter lab`, or open them in VS Code.
- `jupyter`/`ipykernel` are installed in `.venv` but are **not** declared in `pyproject.toml`, so `uv sync` may remove them. To keep them, add them with `uv add --dev ipykernel jupyter`.
- There are no tests, no linter config and no build step.
- On this machine `python` on PATH is the Microsoft Store stub. Use `uv run python` or `.venv/Scripts/python.exe`.

## Notebook conventions

- Each notebook starts with `load_dotenv()` and copies keys from `.env` into `os.environ`. `.env` currently defines `Google_API_KEY`, `Groq_API_KEY` and `OpenAI_API_KEY` (mixed case). The notebooks read both those names and upper-case ones such as `GOOGLE_API_KEY`/`GROQ_API_KEY`. That only works because Windows env vars are case-insensitive, and it would break on Linux/macOS.
- Models are created with `init_chat_model("<provider>:<model>")`, for example `google_genai:gemini-3.5-flash-lite` or `groq:openai/gpt-oss-120b`. Some cells also show the provider classes directly (`ChatGoogleGenerativeAI`, `ChatGroq`), using `getpass` for keys.
- Agents use `langchain.agents.create_agent` with plain Python functions as tools. Tools for direct model use are written with `@tool` plus `model.bind_tools([...])`.
- For a cell-by-cell explanation of a notebook, use the project subagent `notebook-explainer` (`.claude/agents/notebook-explainer.md`). It only reads files.
- Cells call live LLM APIs. Running them needs valid keys and network access and costs money.

## Version control (always)

- Git repo, remote `origin` = https://github.com/alohia-tech/LancgChainCourse (public), branch `main`.
- After every meaningful change: commit with a clear, descriptive message, then `git push`, so every working state is saved on GitHub and easy to revert.
- Keep commits small and focused (one logical change per commit).
- Never commit secrets. API keys live only in `.env`, which is gitignored. The repo is **public**: check notebooks **and their saved outputs** for keys before committing (for example, printed `os.environ` values or `getpass` echoes).
- To undo something, prefer `git revert <commit>` (keeps history) over rewriting history; never force-push `main` without asking.
