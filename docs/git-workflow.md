# Git & Repository Workflow

This project uses one documentation hub and separate repositories for implementation weeks. Each repository has its own Git history and remote.

## 1. Local workspace layout

Keep the hub and weekly repositories as sibling folders, not one Git repository inside another:

```text
robotics-projects/
├── Project-1-Mobile-Robot-Vision/   # documentation hub
├── robot-telemetry-diagnostics/     # Week 1 implementation
├── week-02-differential-drive-simulator/
├── week-03-ros2-core/
└── ...
```

Do not create or clone a weekly repository inside the hub folder. Nested repositories can lead to confusing Git behavior and accidental submodule entries.

## 2. Clone the hub and the existing Week 1 repository

From Git Bash or a Linux terminal:

```bash
mkdir -p ~/robotics-projects
cd ~/robotics-projects

git clone https://github.com/Loveleen-Bains/Project-1-Mobile-Robot-Vision.git
git clone https://github.com/Loveleen-Bains/robot-telemetry-diagnostics.git
```

Open the folder you want to work on in VS Code. The hub stores the roadmap and documentation; the Week 1 folder stores RoboDiag's source code, tests, data, and reports.

## 3. Create a repository for a future week

When a week's implementation is ready to begin:

1. Create a new public repository on GitHub using the agreed week number and a descriptive project name, for example `week-02-differential-drive-simulator`.
2. Leave the repository empty (do not pre-create a README, license, or .gitignore if you will push an existing local project).
3. Clone it into `~/robotics-projects/`, alongside the hub.
4. Add the week's implementation, documentation, tests, sample data, and assets as appropriate.
5. Add a project-specific `.gitignore` before staging files.

## 4. Commit and push

From inside the weekly repository:

```bash
git status
git add .
git status
git commit -m "feat: implement [short description]"
git push -u origin main
```

Review the second `git status` before committing. Confirm that no virtual environment, secret, personal path, large generated build directory, or unrelated file is staged.

Useful commit message prefixes:

- `feat:` new functionality
- `fix:` bug fix
- `docs:` documentation only
- `test:` tests added or updated
- `refactor:` code structure changed without changing behavior
- `chore:` tooling or maintenance

## 5. Update the project hub

After pushing a meaningful milestone:

1. Add the new repository link to the roadmap table in the hub's `README.md`.
2. Update `docs/weekly-progress.md` with the actual status and a short summary.
3. Link evidence such as test results, screenshots, diagrams, or a demo video.
4. Commit and push the hub documentation changes separately.

Do not mark a week complete until the implementation has been run and its stated checks have passed.

## 6. Before every push

- [ ] I am in the intended repository (`git status` and `pwd`).
- [ ] The remote points to the correct GitHub repository (`git remote -v`).
- [ ] No `.env`, credentials, tokens, or private keys are staged.
- [ ] No `.venv/`, build output, cache, or generated files are staged.
- [ ] The README run instructions match the current implementation.
- [ ] Tests and results are reported accurately.
- [ ] The commit message describes the change.

## Repository naming

Keep names descriptive and consistent. The established Week 1 repository `robot-telemetry-diagnostics` remains unchanged to preserve its existing identity. Future weekly repositories can use the `week-XX-short-project-name` pattern.
