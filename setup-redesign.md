Initialize the current project directory as a git repository and push it to GitHub under the account PatrykPut.

Follow these steps exactly:

1. Get the current working directory name — this becomes the GitHub repo name.

2. Check if the directory is already a git repo (`git rev-parse --is-inside-work-tree`). If it already is, skip `git init`.

3. If not a git repo, run `git init`.

4. Check if there are any commits yet. If not, stage all files and create an initial commit:
   ```
   git add .
   git commit -m "Initial commit"
   ```
   Skip this if commits already exist.

5. Create the GitHub repository using gh CLI (private by default):
   ```
   gh repo create PatrykPut/<dirname> --private --source=. --remote=origin --push
   ```
   If the repo already exists on GitHub, just add the remote and push:
   ```
   git remote add origin https://github.com/PatrykPut/<dirname>.git
   git push -u origin main
   ```
   Handle the case where the default branch is `master` instead of `main`.

6. Report the final GitHub URL to the user.

Important notes:
- Never force-push.
- If `origin` remote already exists, skip adding it.
- If the branch is `master`, push `master`, not `main`.
- Ask the user before overwriting any existing remote URL.
