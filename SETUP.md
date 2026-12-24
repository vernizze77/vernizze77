# Setup

1. Create a **public** GitHub repository whose name is exactly your GitHub username. This is what makes it your profile README.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. In `README.md`, replace every `SEU_USUARIO` with your exact GitHub username.
4. Commit the files to the `main` branch.
5. Open **Settings → Actions → General** and make sure workflows are allowed to run.
6. Under **Settings → Actions → General → Workflow permissions**, enable read and write permissions if the workflow needs them.
7. Open **Actions → Generate contribution snake → Run workflow** once. The workflow publishes the SVGs to the `output` branch.
8. After the `output` branch is created, the snake image in the README will load.

## Files

- `README.md` — profile homepage content.
- `assets/banner.png` — custom blue DevOps banner.
- `.github/workflows/snake.yml` — scheduled contribution animation.

## Personalization notes

- The technology icons are a learning roadmap, not a declaration of proficiency.
- Replace the planned projects with links only after publishing the corresponding repositories.
- Add a LinkedIn or contact address only if you want it public.
