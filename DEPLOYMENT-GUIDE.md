# Douglaswood Scout Centre - Deployment Guide

## ✅ Website Files Ready

Your website is complete and ready to deploy!

**Location:** `C:\Users\user\.openclaw\workspace\douglaswood-website\`
**ZIP File:** `C:\Users\user\.openclaw\workspace\douglaswood-deploy.zip` (1.3 MB)

---

## 🚀 OPTION 1: Netlify Drop (Easiest - 2 Minutes)

**Best for:** Quick deployment, custom domain, free hosting

### Step 1: Go to Netlify Drop
1. Open your browser
2. Go to **https://app.netlify.com/drop**
3. (Optional) Create free account for easier management

### Step 2: Upload Website
1. Find the file: `douglaswood-deploy.zip`
   - Location: `C:\Users\user\.openclaw\workspace\douglaswood-deploy.zip`
2. **Drag and drop** the ZIP file onto the Netlify page
3. Wait 10-20 seconds for deployment

### Step 3: Get Your URL
- Netlify will give you a random URL like:
  - `https://lucky-fox-123456.netlify.app`
- Your website is now LIVE! 🎉

### Step 4: (Optional) Rename Site
1. Click "Site settings" in Netlify dashboard
2. Change site name to something memorable:
   - `douglaswood-scout-centre` 
   - URL becomes: `https://douglaswood-scout-centre.netlify.app`

---

## 🌐 OPTION 2: Connect Custom Domain

Once deployed, connect your own domain:

### Step 1: Buy Domain (if you don't have one)
Recommended registrars:
- **Namecheap** (cheapest, ~£8/year)
- **GoDaddy** (popular)
- **Google Domains** (simple)
- **Cloudflare** (good features)

Suggested domains:
- `douglaswoodscoutcentre.co.uk`
- `douglaswood.org.uk`
- `visitdouglaswood.co.uk`

### Step 2: Add Domain in Netlify
1. In Netlify dashboard, go to **Domain settings**
2. Click **"Add custom domain"**
3. Enter your domain name
4. Click **Verify**

### Step 3: Update DNS Records
Netlify will show you DNS records like:

| Type | Name | Value |
|------|------|-------|
| A | @ | 75.2.60.5 |
| CNAME | www | yoursite.netlify.app |

Go to your domain registrar and add these DNS records.

### Step 4: Wait for SSL
- Netlify automatically provides **free SSL certificate** (HTTPS)
- Usually takes 5-15 minutes
- You'll see a green lock 🔒 in browser

---

## 📦 OPTION 3: GitHub Pages (Alternative)

**Best for:** Developers, version control, free forever

### Step 1: Create GitHub Account
1. Go to **https://github.com/signup**
2. Create free account
3. Verify email

### Step 2: Create Repository
1. Click **"New repository"**
2. Name: `douglaswood-scout-centre`
3. Make it **Public**
4. Click **Create repository**

### Step 3: Upload Files
1. In your new repository, click **"uploading an existing file"**
2. Extract `douglaswood-deploy.zip` on your computer
3. Upload all files (index.html, styles.css, script.js, images/)
4. Click **Commit changes**

### Step 4: Enable GitHub Pages
1. Go to **Settings** tab
2. Click **Pages** in left menu
3. Under "Source", select **Deploy from a branch**
4. Select **main** branch
5. Click **Save**

### Step 5: Get Your URL
- URL will be: `https://yourusername.github.io/douglaswood-scout-centre`
- Wait 2-5 minutes for deployment

### Step 6: Custom Domain (Optional)
1. In GitHub Pages settings, add your custom domain
2. Create file `CNAME` in repository with your domain
3. Update DNS at your registrar

---

## 🔧 OPTION 4: Traditional Web Hosting

**Best for:** Email accounts, multiple sites, full control

### Recommended Hosts:
| Provider | Price | Features |
|----------|-------|----------|
| SiteGround | £3-6/month | Fast, good support |
| Bluehost | £3-8/month | Popular, WordPress |
| GoDaddy | £4-10/month | Well known |

### Steps:
1. Buy hosting package
2. Log in to cPanel
3. Go to **File Manager**
4. Upload files to `public_html` folder
5. Your site is live at your domain!

---

## 📋 Files Included

```
douglaswood-website/
├── index.html          (Main website file)
├── styles.css          (Styling & design)
├── script.js           (Interactive features)
├── README.md           (Documentation)
└── images/
    ├── logo.png                    (Douglaswood logo)
    ├── hero-campsite.jpg          (Hero background)
    ├── campsite-map.jpg           (Site map)
    ├── campsite-photo1.jpg        (Your aerial photo 1)
    └── campsite-photo2.jpg        (Your aerial photo 2)
```

---

## 🎨 Making Updates Later

### To Update Content:
1. Edit files in `douglaswood-website` folder
2. Re-zip the folder
3. Re-deploy to Netlify (drag new ZIP)

### To Change Contact Email:
Edit `index.html`:
- Find: `bookings@douglaswood.org.uk`
- Replace with your email

### To Change Colors:
Edit `styles.css`:
- Find `--accent-primary: #00d4aa;`
- Change to your preferred color

---

## ⚡ Quick Checklist

**For Netlify Drop (Easiest):**
- [ ] Go to https://app.netlify.com/drop
- [ ] Drag `douglaswood-deploy.zip`
- [ ] Get live URL
- [ ] (Optional) Add custom domain

**For Custom Domain:**
- [ ] Buy domain from registrar
- [ ] Add domain in Netlify
- [ ] Update DNS records
- [ ] Wait for SSL certificate

---

## 📞 Need Help?

**If you get stuck:**
1. Check this guide again
2. Netlify has excellent documentation: https://docs.netlify.com
3. Most issues are DNS-related (wait 24-48 hours for propagation)

**Website Status:** ✅ Ready for deployment
**Recommended Method:** Netlify Drop
**Estimated Time:** 2-5 minutes

---

## 🎯 Next Steps

1. **Choose your deployment method** (Netlify recommended)
2. **Get your website live** (follow steps above)
3. **Test the website** (click all links, check mobile)
4. **Add custom domain** (optional, can do later)
5. **Share with others!** 🎉

---

*Generated: 2026-02-09*
*Website Version: 1.0*
*Ready for ownership transfer*
