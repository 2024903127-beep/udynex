# Udynex Pvt Ltd — Official Website

**Built for Rahul Mishra | CEO & Founder, Udynex Pvt Ltd**

---

## 📁 File Structure

```
udynex-website/
├── index.html              ← Main homepage
├── netlify.toml            ← Netlify deployment config
├── README.md               ← This file
├── assets/
│   ├── css/
│   │   └── style.css       ← All styles
│   ├── js/
│   │   └── main.js         ← All JavaScript
│   └── images/
│       └── rahul-mishra.jpg ← Founder photo (replace anytime)
└── pages/
    ├── privacy.html        ← Privacy Policy
    ├── terms.html          ← Terms & Conditions
    ├── disclaimer.html     ← Disclaimer
    └── refund.html         ← Refund & Cancellation Policy
```

---

## 🚀 Deployment: GitHub → Netlify

### Step 1 — Upload to GitHub
1. Create a new repository on GitHub (e.g., `udynex-website`)
2. Upload all files from this folder to the repo (drag & drop or Git)

### Step 2 — Connect Netlify
1. Go to [netlify.com](https://netlify.com) → Sign up / Log in
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** → Select your `udynex-website` repo
4. Build settings: Leave as default (no build command needed)
5. Click **"Deploy site"** ✅

### Step 3 — Custom Domain
1. In Netlify → Site settings → **Domain management**
2. Add your custom domain (e.g., `udynex.com`)
3. Update your domain's DNS nameservers to Netlify's:
   - `dns1.p01.nsone.net`
   - `dns2.p01.nsone.net`
   - `dns3.p01.nsone.net`
   - `dns4.p01.nsone.net`

---

## 🖼️ Replacing the Founder Photo
- Simply replace `assets/images/rahul-mishra.jpg` with your new photo
- Keep the same filename: `rahul-mishra.jpg`
- Recommended: 400×530px, portrait orientation, JPG format

## ✏️ Updating Contact Info
- Open `index.html` and search for `hello@udynex.com`
- Replace with your actual email addresses
- Update phone number and social media links in the footer

## 🎨 Changing Colors
- Open `assets/css/style.css`
- Edit the CSS variables at the top under `:root { ... }`
  - `--accent: #00D4FF` → Main cyan/blue accent
  - `--accent2: #7B2FFF` → Purple accent
  - `--primary: #0A0F1E` → Dark navy background

---

## 📋 Legal Pages — What to Update

All legal pages are in `pages/` folder. Update these fields:
- **Company CIN** (footer of index.html): `[Your CIN Here]`
- **Email addresses**: Replace `hello@udynex.com` with your real email
- **Dates**: Update "Last Updated" dates when you make changes
- **GST Number**: Add in Terms & Conditions if registered

---

**© 2025 Udynex Pvt Ltd · Delhi, India**
