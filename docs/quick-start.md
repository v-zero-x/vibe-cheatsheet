# Quick Start Guide
## Get Up and Running with Vibe Coding in Minutes

This guide will walk you through setting up everything you need to start vibe coding with Claude Code.

## System Requirements

Before we begin, make sure you have:
- **Internet connection** for downloading tools and authentication
- **Administrator access** on your computer for installations
- **Modern operating system**: Windows 10+, macOS 10.15+, or recent Linux distribution
- **About 500MB of free disk space** for all tools

## Table of Contents

1. [Create a GitHub Account](#create-a-github-account)
2. [Install Claude Code](#install-claude-code)
3. [Install GitHub CLI](#install-github-cli)
4. [Configure Your Tools](#configure-your-tools)
5. [Test Your Setup](#test-your-setup)
6. [Your First Vibe Coding Project](#your-first-vibe-coding-project)

---

## Create a GitHub Account

If you don't already have a GitHub account:

1. Go to [github.com](https://github.com)
2. Click "Sign up" 
3. Choose a username (this will be part of your project URLs)
4. Enter your email and create a password
5. Verify your account via email
6. Choose the free plan (perfect for getting started)

**Why you need GitHub:** It's where you'll store and share your projects, and Claude Code integrates seamlessly with it.

---

## Install Claude Code

### Option 1: NPM Install (Requires Node.js 18+)

If you have Node.js installed:
```bash
npm install -g @anthropic-ai/claude-code
```

### Option 2: Native Install (Recommended for Beginners)

**macOS/Linux/WSL:**
```bash
curl -fsSL claude.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**What this does:** Downloads and installs Claude Code directly on your system without requiring Node.js.

**Note:** Native install is currently in beta. If you encounter issues, use the NPM install method instead.

---

## Install GitHub CLI

The GitHub CLI lets Claude Code automatically create repositories, commits, and pull requests for you.

### macOS

**Using Homebrew (recommended):**
```bash
brew install gh
```

**Don't have Homebrew?** Install it first:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Windows

**Using WinGet (Windows 10/11):**
```powershell
winget install --id GitHub.cli
```

**Using Chocolatey:**
```powershell
choco install gh
```

**Don't have either?** Download the installer from [cli.github.com](https://cli.github.com)

### Alternative: Download Directly

Visit [cli.github.com](https://cli.github.com) and download the installer for your operating system.

---

## Configure Your Tools

### 1. Authenticate with GitHub CLI

Open your terminal and run:
```bash
gh auth login
```

Follow the prompts:
- Choose "GitHub.com"
- Choose "HTTPS" (recommended for beginners)
- Say "Yes" to authenticate Git with your GitHub credentials
- Choose "Login with a web browser"
- Copy the one-time code and press Enter
- Complete authentication in your browser

### 2. Set up Git (if not already done)

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Use the same email you used for your GitHub account.

---

## Test Your Setup

Let's make sure everything is working:

### 1. Test Claude Code
```bash
claude --version
```
You should see a version number.

### 2. Test GitHub CLI
```bash
gh --version
```
You should see version information.

### 3. Test Git
```bash
git --version
```
You should see Git version information.

### 4. Test GitHub Authentication
```bash
gh auth status
```
You should see "Logged in to github.com as [your-username]"

---

## Your First Vibe Coding Project

Now let's create your first project with Claude Code:

### 1. Create a Project Directory
```bash
mkdir my-first-app
cd my-first-app
```

### 2. Start Claude Code
```bash
claude
```

### 3. Try Your First Vibe Coding Command

When Claude Code starts, try this:

```
I want to create a simple web page that says "Hello, World!" with a colorful background and a button that changes the text when clicked. Make it look modern and friendly.
```

### 4. Let Claude Work Its Magic

Claude will:
- Create the HTML, CSS, and JavaScript files
- Set up the project structure
- Make it look great
- Test that everything works

### 5. See Your Creation

Claude will tell you how to open your web page. Usually, you can just open the HTML file in your browser!

---

## Troubleshooting

### "Command not found" errors

**For Claude Code:**
- Close and reopen your terminal
- On macOS, you might need to restart Terminal completely
- Make sure the installation completed successfully

**For GitHub CLI:**
- Try restarting your terminal
- On Windows, make sure you're using PowerShell or Command Prompt as Administrator

### Authentication Issues

**GitHub CLI login problems:**
- Make sure you're connected to the internet
- Try `gh auth logout` then `gh auth login` again
- Check that you're using the correct GitHub credentials

### Permission Errors

**macOS/Linux:**
- You might need to run commands with `sudo` (but avoid this with npm installs)
- Make sure your user has permission to install software

**Windows:**
- Run PowerShell as Administrator
- Make sure Windows Defender isn't blocking the installation

---

## What's Next?

🎉 **Congratulations!** You're ready to start vibe coding.

**Next Steps:**
1. Read the [Complete Vibe Coding Cheatsheet](vibe-coding-cheatsheet.md)
2. Try the examples in the cheatsheet
3. Start building something you actually want to use
4. Share your creations with friends!

**Remember:** The best way to learn vibe coding is to start with a problem you want to solve. What would make your daily life easier? That's your first project!

---

## Additional Resources

- [Official Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [GitHub CLI Manual](https://cli.github.com/manual/)
- [Git Basics Tutorial](https://git-scm.com/docs/gittutorial)
- [Vibe Coding Research & Background](research-findings.md)

---

**Need help?** Open an issue in this repository or check the [troubleshooting section](vibe-coding-cheatsheet.md#troubleshooting-when-you-get-stuck) of the main cheatsheet.