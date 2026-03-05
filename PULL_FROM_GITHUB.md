# How to Pull Projects from GitHub to Your Local PC

## 📥 **Three Methods to Pull from GitHub**

### **Method 1: Clone a Repository (New Project)**
Use this when you want to download a GitHub repository for the first time.

#### **Step-by-Step:**

1. **Find the Repository URL on GitHub:**
   - Go to your GitHub repository page (e.g., `https://github.com/kevinkipruto/java-calculator`)
   - Click the green "Code" button
   - Copy the HTTPS URL (e.g., `https://github.com/kevinkipruto/java-calculator.git`)

2. **Open PowerShell/Command Prompt:**
   ```powershell
   # Navigate to where you want to store the project
   cd "C:\Users\Administrator\Documents"
   ```

3. **Clone the Repository:**
   ```powershell
   git clone https://github.com/kevinkipruto/java-calculator.git
   ```

4. **Navigate into the Project:**
   ```powershell
   cd java-calculator
   ```

### **Method 2: Pull Updates (Existing Repository)**
Use this when you already have a local repository and want to get the latest changes.

#### **Step-by-Step:**

1. **Navigate to Your Local Repository:**
   ```powershell
   cd "C:\Users\Administrator\Documents\Cline\Test1\Test1"
   ```

2. **Check Current Status:**
   ```powershell
   git status
   ```

3. **Pull Latest Changes:**
   ```powershell
   git pull origin main
   ```

4. **If You Have Local Changes:**
   ```powershell
   # Save your changes first
   git add .
   git commit -m "Save my local changes before pulling"
   
   # Then pull
   git pull origin main
   
   # If there are conflicts, resolve them and then:
   git add .
   git commit -m "Resolve merge conflicts"
   ```

### **Method 3: Using GitHub Desktop**
For a graphical interface, use GitHub Desktop.

#### **Step-by-Step:**

1. **Install GitHub Desktop:**
   - Download from: https://desktop.github.com/
   - Install and log in with your GitHub account

2. **Clone a Repository:**
   - Click "File" → "Clone Repository"
   - Select the repository from your GitHub account
   - Choose local path
   - Click "Clone"

3. **Pull Updates:**
   - Open the repository in GitHub Desktop
   - Click "Fetch origin" to check for updates
   - Click "Pull origin" to download updates

## 🔍 **Finding Your GitHub Repositories**

### **To List Your Repositories:**

#### **Via GitHub Website:**
1. Go to: `https://github.com/kevinkipruto?tab=repositories`
2. You'll see all your repositories
3. Click on any repository to view it

#### **Via Command Line (if you have GitHub CLI):**
```powershell
# Install GitHub CLI first
winget install --id GitHub.cli

# Log in to GitHub
gh auth login

# List your repositories
gh repo list
```

## 📁 **Example: Pull Your Java Calculator Project**

Since you already have the `java-calculator` repository locally, here's how to pull updates:

### **If You Made Changes on GitHub.com:**
1. **Check for Updates:**
   ```powershell
   cd "C:\Users\Administrator\Documents\Cline\Test1\Test1"
   git fetch origin
   ```

2. **See What Changed:**
   ```powershell
   git log origin/main..HEAD  # Your local commits
   git log HEAD..origin/main  # Remote commits you don't have
   ```

3. **Pull the Updates:**
   ```powershell
   git pull origin main
   ```

## 🔄 **Common Git Pull Scenarios**

### **Scenario 1: Simple Pull (No Conflicts)**
```powershell
git pull origin main
```

### **Scenario 2: Pull with Rebase (Clean History)**
```powershell
git pull --rebase origin main
```

### **Scenario 3: Force Pull (Overwrite Local Changes)**
**Warning: This will discard local changes!**
```powershell
git fetch origin
git reset --hard origin/main
```

### **Scenario 4: Pull Specific Branch**
```powershell
git checkout develop          # Switch to develop branch
git pull origin develop       # Pull develop branch
```

## 🛠️ **Troubleshooting**

### **Error: "Your local changes would be overwritten"**
**Solution 1: Stash changes**
```powershell
git stash              # Save changes temporarily
git pull origin main   # Pull updates
git stash pop          # Restore your changes
```

**Solution 2: Commit changes first**
```powershell
git add .
git commit -m "Save before pull"
git pull origin main
```

### **Error: "No tracking information"**
```powershell
# Set upstream tracking
git branch --set-upstream-to=origin/main main
git pull
```

### **Error: Authentication Failed**
```powershell
# Update credentials
git config --global credential.helper manager
# Then try pull again
```

## 📋 **Step-by-Step Pull Process**

### **For a New Project:**
```powershell
# 1. Choose directory
cd "C:\Users\Administrator\Documents\Projects"

# 2. Clone repository
git clone https://github.com/kevinkipruto/repository-name.git

# 3. Navigate into project
cd repository-name

# 4. Verify
git status
```

### **For an Existing Project:**
```powershell
# 1. Navigate to project
cd "C:\Users\Administrator\Documents\Cline\Test1\Test1"

# 2. Check current status
git status

# 3. Pull updates
git pull origin main

# 4. Verify updates
git log --oneline -5
```

## 🌐 **Viewing Your GitHub Repositories Online**

### **To See All Your Repositories:**
1. Go to: `https://github.com/kevinkipruto`
2. Click on the "Repositories" tab
3. You'll see all your public repositories

### **Repository URLs:**
- **Your Profile**: `https://github.com/kevinkipruto`
- **Your Repositories**: `https://github.com/kevinkipruto?tab=repositories`
- **Java Calculator**: `https://github.com/kevinkipruto/java-calculator`

## 🔧 **Useful Git Commands for Pulling**

```powershell
# Check remote URL
git remote -v

# Check available branches
git branch -a

# Pull specific branch
git pull origin branch-name

# Pull with verbose output
git pull --verbose origin main

# See what will be pulled (dry run)
git fetch --dry-run origin main
```

## 🎯 **Quick Reference**

### **Clone (First Time):**
```powershell
git clone https://github.com/username/repository.git
```

### **Pull (Get Updates):**
```powershell
git pull origin main
```

### **Fetch (Check for Updates):**
```powershell
git fetch origin
```

### **Check Status:**
```powershell
git status
git log --oneline -5
```

## 💡 **Pro Tips**

1. **Always pull before starting work:**
   ```powershell
   git pull origin main
   ```

2. **Create feature branches for new work:**
   ```powershell
   git checkout -b feature/new-feature
   git pull origin main
   ```

3. **Use GitHub Desktop for visual merging**
4. **Regularly sync with:**
   ```powershell
   git fetch origin
   git status
   ```

Now you're ready to pull any project from your GitHub account to your local PC! 🚀