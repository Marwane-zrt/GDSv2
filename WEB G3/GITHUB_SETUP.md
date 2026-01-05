# 🚀 How to Upload to GitHub

## Step 1: Install Git

1. Download Git from: https://git-scm.com/download/win
2. Run the installer and follow the setup wizard
3. Restart your terminal/PowerShell after installation

## Step 2: Create GitHub Account (if you don't have one)

1. Go to: https://github.com
2. Sign up for a free account
3. Verify your email

## Step 3: Create a New Repository on GitHub

1. Log in to GitHub
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name it: `stock-management-system` (or any name you like)
5. Make it **Public** or **Private**
6. **DO NOT** check "Initialize with README" (we already have one)
7. Click "Create repository"

## Step 4: Upload Your Files Using Git Commands

Open PowerShell in your project folder (`C:\Users\elhat\WEB G3`) and run these commands:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: Stock Management System"

# Add your GitHub repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/stock-management-system.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 5: Alternative - Upload Using GitHub Desktop

If you prefer a visual interface:

1. Download GitHub Desktop: https://desktop.github.com/
2. Install and sign in with your GitHub account
3. Click "File" → "Add Local Repository"
4. Select your folder: `C:\Users\elhat\WEB G3`
5. Click "Publish repository"
6. Choose a name and click "Publish"

## Step 6: Alternative - Upload Using GitHub Website

1. Go to your new repository on GitHub
2. Click "uploading an existing file"
3. Drag and drop all your files (except .gitignore and README.md if they're already there)
4. Click "Commit changes"

## Files Ready for GitHub

✅ All HTML files
✅ All JavaScript files
✅ CSS file
✅ Sample JSON file
✅ README.md
✅ .gitignore

## Your Repository Will Include:

- 📄 `index.html` - Home page
- 📄 `login.html` - Login page
- 📄 `dashboard.html` - Dashboard page
- 📄 `add-delete.html` - Add & Delete page
- 📄 `modify.html` - Modify page
- 🎨 `styles.css` - All styles
- 📜 `auth.js` - Authentication
- 📜 `login.js` - Login functionality
- 📜 `dashboard.js` - Dashboard functionality
- 📜 `add-delete.js` - Add/Delete functionality
- 📜 `modify.js` - Modify functionality
- 📦 `sample-stock-data.json` - Sample data
- 📖 `README.md` - Documentation
- 🚫 `.gitignore` - Git ignore file

## After Uploading

Your project will be live on GitHub and you can:
- Share the repository link with others
- Clone it on other computers
- Continue making changes and pushing updates
- Use GitHub Pages to host it online (free!)

## Next Steps After Upload

1. Go to your repository on GitHub
2. Click "Settings"
3. Scroll to "Pages"
4. Select "Deploy from a branch"
5. Choose "main" branch and "/ (root)"
6. Click "Save"
7. Your site will be live at: `https://YOUR_USERNAME.github.io/stock-management-system/`

