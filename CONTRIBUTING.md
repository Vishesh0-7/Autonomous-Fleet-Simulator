# Contributing to Warehouse Fleet Simulator

Thank you for helping improve this project. Contributions are welcome from first-time contributors and experienced maintainers alike.

## Getting Started

1. Fork the repository on GitHub.
2. Clone your fork locally.
3. Create a new branch for your work.
4. Set up the backend environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

5. If you are working on the frontend, install its dependencies too:

```powershell
cd frontend
npm install
```

6. Run the backend locally with `python app.py`. If you are changing the UI, also run the frontend dev server from the `frontend/` directory.

## Coding Standards

- Keep changes focused and easy to review.
- Follow the existing project style and keep Python code readable and well-structured.
- Prefer clear names over clever shorthand.
- Add or update tests when behavior changes.
- Avoid unrelated refactors in the same pull request.

### Branch Naming

Use a branch name that makes the purpose obvious. Good examples:

- `feature/add-robot-status-summary`
- `fix/23-battery-update-bug`
- `docs/update-contributing-guide`

If your work is tied to an issue, include the issue number when possible.

## Picking Up an Open Issue

Begin by filtering for beginner-friendly work on GitHub:

- `label:"good first issue"`
- `label:"help wanted"`

If the repository does not yet have a `good first issue` label, maintainers should add it for issues that are suitable for new contributors. When you want to claim an issue, comment on it with something like `assign me` or `I'd like to work on this` so it can be assigned to you.

## Submitting a Pull Request

1. Create a branch from the latest `main` branch.
2. Make your changes and keep the pull request narrow in scope.
3. Run the relevant checks locally.
4. Open a pull request using the template in this repository.
5. Link the related issue in the pull request description when applicable.
6. Be responsive to review feedback and update the branch as needed.

## Before You Open a PR

- Confirm the code runs locally.
- Check that the change matches the issue or feature request.
- Remove debug output and temporary code.
- Update docs if the change affects setup, usage, or behavior.

## Help Grow the Project

If you find this repository useful, please consider starring and forking it. That helps increase visibility and makes it easier for new contributors to discover the project.

Thanks again for contributing.