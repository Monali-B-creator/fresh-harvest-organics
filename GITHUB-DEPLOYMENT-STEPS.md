# 🚀 GitHub Pages Deployment - Step-by-Step Guide

Follow these steps exactly to deploy your website and get a shareable link!

---

## Step 1: Create GitHub Account (2 minutes)

1. **Open GitHub in your browser:**
   - Go to: https://github.com/signup
   
2. **Fill in the signup form:**
   - Enter your email address
   - Create a password (strong password recommended)
   - Choose a username (this will be in your website URL!)
     - Example: If you choose "freshharvestfarm", your site will be:
     - `https://freshharvestfarm.github.io/fresh-harvest-organics`
   
3. **Verify your account:**
   - Complete the puzzle/verification
   - Check your email for verification code
   - Enter the code
   
4. **Choose Free plan:**
   - Select "Free" (it's perfect for your needs!)
   - Click "Continue"

✅ **Done!** You now have a GitHub account.

---

## Step 2: Create a New Repository (1 minute)

1. **After logging in, click the "+" icon** (top right corner)
   - Select "New repository"

2. **Fill in repository details:**
   - **Repository name:** `fresh-harvest-organics`
   - **Description:** "Fresh Harvest Organics - Organic Farm Website"
   - **Public:** ✓ (must be public for free GitHub Pages)
   - **DO NOT check:** "Add a README file" (we already have one)
   - **DO NOT add:** .gitignore or license (we have these)

3. **Click "Create repository"**

✅ **Done!** Your repository is created.

---

## Step 3: Upload Your Website Files (2 minutes)

### Option A: Using GitHub Web Interface (Easiest)

1. **On your new repository page, click "uploading an existing file"**

2. **Drag and drop ALL files from your fresh-harvest-organics folder:**
   - index.html
   - README.md
   - DEPLOYMENT.md
   - QUICK-START.md
   - .gitignore
   - css/ folder (with styles.css inside)
   - js/ folder (with script.js inside)
   - images/ folder (empty for now)

3. **Add commit message:**
   - Type: "Initial commit - Fresh Harvest Organics website"

4. **Click "Commit changes"**

✅ **Done!** Your files are uploaded.

### Option B: Using Git Commands (Alternative)

If you prefer using terminal:

```bash
# Navigate to your project
cd /Users/monalimonalisabehera/Desktop/fresh-harvest-organics

# Initialize git
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit - Fresh Harvest Organics website"

# Add remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/fresh-harvest-organics.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## Step 4: Enable GitHub Pages (1 minute)

1. **In your repository, click "Settings"** (top menu)

2. **Scroll down and click "Pages"** (left sidebar)

3. **Under "Source":**
   - Branch: Select "main" (or "master")
   - Folder: Select "/ (root)"
   - Click "Save"

4. **Wait 1-2 minutes** for deployment

5. **Refresh the page** - You'll see a green box with your URL:
   ```
   Your site is live at https://YOUR-USERNAME.github.io/fresh-harvest-organics/
   ```

✅ **Done!** Your website is LIVE!

---

## Step 5: Share Your Website Link! 🎉

**Your website URL will be:**
```
https://YOUR-USERNAME.github.io/fresh-harvest-organics/
```

**Share this link with:**
- ✓ Your friend
- ✓ Customers
- ✓ Social media
- ✓ Anyone in the world!

**The link works:**
- ✓ On any device (phone, tablet, computer)
- ✓ From anywhere in the world
- ✓ 24/7 forever (free!)

---

## 🔄 How to Update Your Website Later

### Method 1: GitHub Web Interface
1. Go to your repository
2. Click on the file you want to edit
3. Click the pencil icon (Edit)
4. Make changes
5. Click "Commit changes"
6. Wait 1-2 minutes - your site updates automatically!

### Method 2: Git Commands
```bash
# Make changes to your files locally
# Then:
git add .
git commit -m "Updated content"
git push
```

---

## 📱 Test Your Live Website

After deployment, test:
1. Open the URL in different browsers
2. Test on mobile phone
3. Share with a friend to verify it works
4. Check all sections load correctly

---

## 🎯 Your Website Features

Once live, your friend can:
- ✓ View all 7 sections (Hero, About, Products, Gallery, Contact, Footer)
- ✓ Navigate smoothly between sections
- ✓ Fill out the contact form
- ✓ View on any device (responsive design)
- ✓ See all animations and effects

---

## 💡 Pro Tips

1. **Bookmark your repository:** Easy access for updates
2. **Star your repository:** Shows on your GitHub profile
3. **Share on social media:** Promote your organic farm
4. **Add real images:** Upload to images/ folder and update HTML
5. **Custom domain:** Can add later (like freshharvestorganics.com)

---

## 🆘 Troubleshooting

### Site not loading?
- Wait 2-3 minutes after enabling Pages
- Check if repository is Public
- Verify index.html is in root folder
- Clear browser cache

### 404 Error?
- Make sure branch is set to "main" in Pages settings
- Verify all files are uploaded
- Check file names are correct (case-sensitive)

### CSS not working?
- Check file paths in index.html
- Ensure css/styles.css exists
- View browser console (F12) for errors

---

## 📞 Need Help?

If you get stuck:
1. Check GitHub's documentation: https://docs.github.com/pages
2. Verify all files are uploaded correctly
3. Make sure repository is Public
4. Wait a few minutes for changes to deploy

---

## ✅ Quick Checklist

- [ ] Created GitHub account
- [ ] Created repository named "fresh-harvest-organics"
- [ ] Uploaded all website files
- [ ] Enabled GitHub Pages in Settings
- [ ] Waited 2 minutes for deployment
- [ ] Tested the live URL
- [ ] Shared link with friend

---

**Once you complete these steps, your website will be live and you can share the link with anyone!** 🌱

**Your shareable URL format:**
```
https://YOUR-USERNAME.github.io/fresh-harvest-organics/
```

**Example:** If your username is "johnsmith", your URL will be:
```
https://johnsmith.github.io/fresh-harvest-organics/
```

---

**Ready to start? Go to https://github.com/signup and follow Step 1!** 🚀