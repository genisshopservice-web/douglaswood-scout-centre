# Douglaswood Scout Centre Website

A complete, responsive website for Douglaswood Scout Centre in Angus, Scotland.

## Overview

This is a static HTML/CSS/JavaScript website designed for easy deployment and ownership transfer. No backend or database required.

## Website Features

- **Homepage** - Hero section with call-to-action buttons
- **About** - History, location, and key features
- **Accommodation** - Carolina Lodge (24 beds) and Larg Centre (34 beds)
- **Camping** - 10 camping areas for ~350 campers
- **Activities** - On-site and nearby attractions (Dundee, Monikie, Crombie)
- **Outdoor Space** - Day and evening booking options
- **Booking** - How to book via Online Scout Manager or email
- **Contact** - Email, location, and embedded map

## Technical Details

- **Type:** Static website (HTML, CSS, JavaScript)
- **Framework:** None (vanilla code)
- **Responsive:** Yes (mobile, tablet, desktop)
- **External Dependencies:** 
  - Google Fonts (Open Sans, Montserrat)
  - Font Awesome icons
  - Google Maps embed
- **No Backend Required:** Can be hosted on any web server

## File Structure

```
douglaswood-website/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🚀 Deployment Guides

**For easy deployment, see:**
- **QUICK-START.md** - Deploy in 3 steps (2 minutes)
- **DEPLOYMENT-GUIDE.md** - Full detailed guide with all options

### Fastest Method: Netlify Drop
1. Go to **https://app.netlify.com/drop**
2. Drag & drop `douglaswood-deploy.zip`
3. Website is live! 🎉

See QUICK-START.md for complete steps.

## Deployment Options

### Option 1: Netlify Drop (Easiest - Recommended)
1. Go to https://app.netlify.com/drop
2. Drag & drop the ZIP file
3. Get instant URL
4. (Optional) Add custom domain

### Option 2: Traditional Web Hosting
1. Upload all files to your web hosting provider
2. Point your domain to the hosting
3. Website is live!

### Option 3: GitHub Pages (Free)
1. Create a GitHub repository
2. Upload these files
3. Enable GitHub Pages in repository settings
4. Website is live at `https://yourusername.github.io/repository-name`

### Option 3: Netlify (Free)
1. Create a Netlify account
2. Drag and drop the folder to deploy
3. Connect your custom domain

### Option 4: Cloudflare Pages (Free)
1. Create a Cloudflare account
2. Upload files directly
3. Connect your custom domain

## Customization Guide

### Change Contact Email
Edit these files and replace `bookings@douglaswood.org.uk`:
- `index.html` (multiple locations in mailto links)
- Update footer contact info

### Change Colors
Edit `styles.css` and modify the CSS variables at the top:
```css
:root {
    --primary-color: #2c5530;     /* Main green */
    --primary-dark: #1e3a21;      /* Darker green */
    --secondary-color: #8b4513;   /* Brown accent */
    --accent-color: #d4a574;      /* Light accent */
    ...
}
```

### Add Real Photos
Replace the placeholder backgrounds in `styles.css`:
- Hero section background
- Camping section background
- Add `<img>` tags in HTML for facility photos

### Update Google Maps
1. Go to Google Maps
2. Search for Douglaswood Scout Centre
3. Click "Share" → "Embed a map"
4. Copy the iframe code
5. Replace the iframe in `index.html` Contact section

### Update Online Scout Manager Link
Find and replace this URL in `index.html`:
```
https://www.onlinescoutmanager.co.uk/v/douglaswood
```

## SEO Optimization

The website includes:
- Meta description
- Proper heading structure (H1, H2, H3)
- Semantic HTML
- Alt text ready for images
- Mobile-friendly design

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- No heavy frameworks
- Minimal external dependencies
- Optimized CSS
- Fast loading times
- Mobile-first responsive design

## Ownership Transfer Checklist

When transferring to new owner:

- [ ] Provide all files (index.html, styles.css, script.js, README.md)
- [ ] Provide domain transfer instructions
- [ ] Provide hosting account access (if applicable)
- [ ] Show how to update email addresses
- [ ] Show how to update Google Maps embed
- [ ] Show how to add/edit content
- [ ] Show how to deploy changes

## Support

For technical issues or questions about the website structure:
1. Check this README
2. Review the code comments
3. Standard HTML/CSS/JS documentation applies

## Legal

- Website template created for Douglaswood Scout Centre
- Ready for ownership transfer
- No proprietary frameworks or licenses required
- Open source (feel free to modify)

---

**Created:** February 2026  
**Ready for ownership transfer to new domain**  
**Contact:** bookings@douglaswood.org.uk
