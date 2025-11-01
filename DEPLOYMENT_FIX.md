# Fix: "Couldn't find app directory" Error

## The Problem
Vercel can't find the `app` directory during deployment, even though it exists locally.

## Solution: How to Deploy Correctly

### Method 1: Deploy via Vercel Website (Recommended)

1. **Go to** [vercel.com](https://vercel.com)
2. **Login/Register** (free account)
3. **Click** "Add New Project"
4. **IMPORTANT - Use Git Import (Not Drag & Drop):**
   - Click "Import Git Repository"
   - Connect your GitHub account
   - Select your repository
   - OR create a new repository and push your code first

5. **Configure Settings:**
   - Framework Preset: **Next.js** (auto-detected)
   - Root Directory: **Leave empty** (use root)
   - Build Command: `npm run build`
   - Output Directory: `.next`
   - Install Command: `npm install`

6. **Click "Deploy"**

### Method 2: If Using Drag & Drop

⚠️ **IMPORTANT:** Make sure to include ALL files:
- ✅ `app/` folder (WITH ALL CONTENTS)
- ✅ `components/` folder
- ✅ `package.json`
- ✅ `next.config.js`
- ✅ `tsconfig.json`
- ✅ `tailwind.config.js`
- ✅ `postcss.config.js`
- ✅ `vercel.json`
- ✅ All other config files

**Steps:**
1. Create a ZIP of your entire project (excluding `node_modules`)
2. Extract it to verify `app/` folder is inside
3. Drag the **entire project folder** (not just contents) to Vercel

### Method 3: Deploy via GitHub (Best Practice)

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Web Dev Agency Landing Page"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

2. **On Vercel:**
   - Import from GitHub
   - Select your repository
   - Vercel will auto-detect everything

### Method 4: Fix Project Root (If Issue Persists)

If Vercel is looking in the wrong directory:

1. In Vercel project settings:
   - Go to **Settings** → **General**
   - Find **Root Directory**
   - Set it to: **`.`** (dot) or leave empty

2. Verify in deployment logs:
   - Check if it says "Deploying from: /vercel/path0"
   - The `app` folder should be at: `/vercel/path0/app`

## Quick Checklist

Before deploying, verify:
- [ ] `app/` folder exists in your project
- [ ] `app/layout.tsx` exists
- [ ] `app/page.tsx` exists
- [ ] `app/globals.css` exists
- [ ] `package.json` has correct dependencies
- [ ] `next.config.js` exists
- [ ] `vercel.json` exists (optional but helpful)

## Why This Happens

This error usually occurs when:
1. ❌ Only some files were uploaded (missing `app` folder)
2. ❌ Uploaded a ZIP file without extracting properly
3. ❌ Project root is set incorrectly in Vercel
4. ❌ Git repository doesn't include the `app` folder

## Verify Your Upload

After uploading, check Vercel's build logs:
- Look for: "Uploaded files: ..."
- Verify `app/` is listed in uploaded files
- If not, the `app` folder wasn't included

## If Still Not Working

1. **Verify locally:**
   ```bash
   npm run build
   ```
   Should work locally.

2. **Check Vercel project settings:**
   - Root Directory: Should be empty or `.`
   - Build Command: `npm run build`
   - Output Directory: `.next`

3. **Try deploying via CLI:**
   ```bash
   vercel login
   vercel --prod
   ```
   This ensures all files are uploaded.

## Current Project Structure

```
curser/
├── app/
│   ├── globals.css      ✅
│   ├── layout.tsx       ✅
│   └── page.tsx         ✅
├── components/          ✅
├── package.json         ✅
├── next.config.js       ✅
└── vercel.json          ✅
```

All files are present and correct!

