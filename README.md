# Wiki Setup Instructions

This directory contains all project documentation for the Video.js Demo project.

## 📍 Two Ways to Use This Wiki

### Option 1: Local Documentation (Current)
- Browse files directly in `wiki/` directory
- Documentation versioned with code
- Updates through normal git commits
- **Best for**: Development and code/doc synchronization

### Option 2: GitHub Wiki (Optional)
GitHub provides a separate wiki feature accessible via the Wiki tab on your repository.

## 🚀 Setting Up GitHub Wiki

### Step 1: Enable Wiki in GitHub
1. Go to your repository on GitHub
2. Click **Settings** → **Features**
3. Check ✅ **Wikis**
4. Go to the **Wiki** tab
5. Click **Create the first page** (just create any page to initialize)

### Step 2: Sync Local Wiki to GitHub
```bash
# One-time sync
./sync-wiki.sh

# Or manually
git clone https://github.com/YOUR_USERNAME/video-js-demo.wiki.git
cp -r wiki/* video-js-demo.wiki/
cd video-js-demo.wiki
git add .
git commit -m "Initial wiki content"
git push
```

### Step 3: Automated Sync (Optional)
Add to `.github/workflows/wiki-sync.yml`:
```yaml
name: Sync Wiki
on:
  push:
    paths:
      - 'wiki/**'
    branches:
      - main

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Sync Wiki
        run: |
          git config --global user.name 'GitHub Action'
          git config --global user.email 'action@github.com'
          ./sync-wiki.sh
```

## 📁 Wiki Structure

```
wiki/
├── Home.md                      # Main landing page
├── Project-Requirements.md      # Project requirements
├── _Sidebar.md                 # GitHub wiki sidebar
├── README.md                   # This file
├── architecture/               # Architecture documentation
├── development/               # Development guides
├── features/                 # Feature documentation
└── deployment/              # Deployment guides
```

## 🔗 Accessing Documentation

### From Code
- Browse `wiki/` directory
- Links in `CLAUDE.md` point here
- Use your IDE to navigate

### From GitHub (if synced)
- Go to repository Wiki tab
- Use sidebar for navigation
- Search functionality available

## 💡 Best Practices

1. **Keep docs close to code** - Update documentation with code changes
2. **Use relative links** - Works both locally and in GitHub wiki
3. **Follow naming conventions** - Use kebab-case for files
4. **Update sidebar** - Keep `_Sidebar.md` current

## 🛠️ Maintenance

### Adding New Pages
1. Create markdown file in appropriate directory
2. Update `_Sidebar.md` with link
3. Update `Home.md` if needed
4. Run `./sync-wiki.sh` if using GitHub wiki

### Updating Existing Pages
- Edit markdown files directly
- Commit changes normally
- Sync to GitHub wiki if needed

## ⚡ Quick Commands

```bash
# View wiki locally
code wiki/Home.md

# Sync to GitHub wiki
./sync-wiki.sh

# Check wiki structure
tree wiki/
```