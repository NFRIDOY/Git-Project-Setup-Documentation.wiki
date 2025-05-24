### Push an Existing Folder to the Repository
1. Navigate to your folder:
   ```bash
   cd existing_folder
   ```
2. Initialize the Git repository:
   ```bash
   git init --initial-branch=main
   ```
3. Add the remote origin:
   ```bash
   git remote add origin https://gitlab.com/username/project_slug.git
   ```
4. Add files and push:
   ```bash
   git add .
   git commit -m "Initial commit"
   git push --set-upstream origin main
   ```