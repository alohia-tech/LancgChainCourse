# LancgChainCourse

LangChain course project: notebooks in `Lchaincourse/`, package code in `src/lancgchaincourse/`, managed with `uv`.

## Version control (always)

- Git repo, remote `origin` = https://github.com/alohia-tech/LancgChainCourse (public), branch `main`.
- After every meaningful change: commit with a clear, descriptive message, then `git push`, so every working state is saved on GitHub and easy to revert.
- Keep commits small and focused (one logical change per commit).
- Never commit secrets. API keys live only in `.env`, which is gitignored. The repo is **public**: check notebooks and outputs for keys before committing.
- To undo something, prefer `git revert <commit>` (keeps history) over rewriting history; never force-push `main` without asking.
