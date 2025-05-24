## Add Files and Push to Repository [HTTPS]
**Using HTTPS (But SSH recommended)**

### Create a New Repository
1. Clone the repository:
   ```bash
   git clone https://gitlab.com/username/project_slug.git
   ```
2. Navigate to the repository:
   ```bash
   cd project_slug
   ```
3. Create and switch to the main branch:
   ```bash
   git switch --create main
   ```
4. Add a README file:
   ```bash
   touch README.md
   git add README.md
   git commit -m "add README"
   git push --set-upstream origin main
   ```