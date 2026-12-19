# Setting Up GitHub Repository

## ✅ Local Git Setup Complete

Your local git repository is ready with the initial commit!

## 📤 Push to GitHub (Follow These Steps)

### 1. Create a New Repository on GitHub

1. Go to https://github.com/new
2. **Repository name**: `DIY-Thermostat` (or your preferred name)
3. **Description**: "Open-source smart thermostat for Lennox furnace with York heat pump, built with ESP32-S3 and ESPHome"
4. **Visibility**: Select **Public** (since this is open-source)
5. **DO NOT** initialize with README, .gitignore, or license (we have these already)
6. Click **Create repository**

### 2. Add Remote and Push

After creating the repository on GitHub, you'll see instructions. Run these commands in your project directory:

```bash
cd /home/bboyle/Media/Development/DIY-Thermostat

# Add the remote (replace YOUR_GITHUB_USERNAME)
git remote add origin https://github.com/bhboyle/DIY-Thermostat.git

# Rename branch to main (GitHub convention)
git branch -m master main

# Push to GitHub
git push -u origin main
```

### 3. Verify on GitHub

Visit: `https://github.com/bhboyle/DIY-Thermostat`

You should see:
- ✅ All 8 files uploaded
- ✅ Initial commit message visible
- ✅ `.gitignore` preventing `secrets.yaml` from being tracked

## 📝 Important: Set Default Branch

1. Go to your repository settings: `Settings > Branches`
2. Set **Default branch** to `main`
3. Save

## 🔐 Protect secrets.yaml

The `.gitignore` file already protects `secrets.yaml` from being committed. When you create `secrets.yaml` with your WiFi credentials, it will NEVER be pushed to GitHub.

**Verify this worked:**
```bash
git status
```

You should NOT see `secrets.yaml` in the output (only `secrets.yaml.example`).

## 📄 Add a License

GitHub recommends adding a LICENSE file. We used MIT License structure. Add it:

```bash
# Create a LICENSE file in your project directory
# Add MIT License text (you can use GitHub's web interface to do this automatically)
```

**Via GitHub web interface:**
1. Go to your repository
2. Click "Add file" → "Create new file"
3. Name it: `LICENSE`
4. Click "Choose a license template"
5. Select "MIT License"
6. Commit the file

## 🎯 Next Steps for GitHub

### Add More Documentation
- Create `docs/` folder for detailed guides
- Add `docs/CIRCUIT_SCHEMATIC.md` (after breadboard testing)
- Add `docs/ASSEMBLY_GUIDE.md` (after successful testing)

### Add GitHub Features
- **Issues**: Enable for bug reports
- **Discussions**: Enable for community Q&A
- **Wiki**: Optional, for extended documentation
- **GitHub Pages**: Optional, for hosting documentation website

### Setup CI/CD (Future)
- ESPHome build validation
- Documentation checks
- Automated firmware releases

## 📌 Git Workflow for Future Development

```bash
# Create a feature branch for new work
git checkout -b feature/phase-2-temperature-control

# Make changes, test locally
# Then commit and push:
git add .
git commit -m "Add temperature-based control logic"
git push origin feature/phase-2-temperature-control

# Create a Pull Request on GitHub
# Review, merge to main when ready
```

## 🔗 Repository Links

- **GitHub**: https://github.com/bhboyle/DIY-Thermostat
- **Clone command**: `git clone https://github.com/bhboyle/DIY-Thermostat.git`

## ✅ Security Checklist

- [x] `.gitignore` prevents `secrets.yaml` from being committed
- [x] `secrets.yaml.example` shows template without credentials
- [x] No API keys in code
- [x] No WiFi passwords in YAML files
- [ ] Review GitHub repository settings for additional security

---

**You're all set to share your project with the world! 🚀**
