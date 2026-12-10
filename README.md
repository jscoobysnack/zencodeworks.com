# Zen Codeworks LLC Website

A simple, polished static website for Zen Codeworks LLC, designed for Apple Developer and Google Play verification.

## 🌐 Pages

- **Home** (`index.html`) - Company overview and contact
- **Privacy Policy** (`privacy.html`) - Mobile app privacy policy
- **Support** (`support.html`) - Help and FAQ
- **Terms of Use** (`terms.html`) - Application terms

## 🚀 Deployment

This is a static website with no build step required. You can deploy it to any static hosting service:

### GitHub Pages

1. Push this repository to GitHub
2. Go to repository Settings → Pages
3. Set Source to "Deploy from a branch"
4. Select the `main` branch and `/ (root)` folder
5. Click Save
6. Your site will be available at the GitHub Pages URL

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in this directory
3. Follow the prompts
4. Your site will be deployed

Or use the [Vercel web interface](https://vercel.com/new):
- Import your git repository
- No build settings needed
- Deploy

### Netlify

1. Drag and drop this folder onto [Netlify Drop](https://app.netlify.com/drop)
2. Or connect your git repository in the Netlify dashboard
3. No build settings needed
4. Deploy

### Cloudflare Pages

1. Go to [Cloudflare Pages](https://pages.cloudflare.com)
2. Connect your git repository
3. Set Build command to: (leave empty)
4. Set Build output directory to: `/`
5. Deploy

## 🌍 DNS Setup at Whois.com

After deploying, configure your DNS at Whois.com:

### For GitHub Pages:
Add these DNS records at your Whois.com registrar:

```
Type: A
Name: @
Value: 185.199.108.153

Type: A
Name: @
Value: 185.199.109.153

Type: A
Name: @
Value: 185.199.110.153

Type: A
Name: @
Value: 185.199.111.153

Type: CNAME
Name: www
Value: <your-username>.github.io
```

### For Vercel:
```
Type: A
Name: @
Value: 76.76.19.19

Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

### For Netlify:
```
Type: A
Name: @
Value: 75.2.60.5

Type: CNAME
Name: www
Value: <your-site-name>.netlify.app
```

### For Cloudflare Pages:
```
Type: CNAME
Name: @
Value: <your-pages-site>.pages.dev

Type: CNAME
Name: www
Value: <your-pages-site>.pages.dev
```

**Note:** DNS propagation can take up to 48 hours, but usually completes within a few hours.

## 📱 Features

- Mobile-responsive design
- Fast loading with no build dependencies
- Accessible HTML
- Minimal, zen-inspired aesthetic
- SEO meta tags and Open Graph tags
- Dark theme with teal/violet accents
- Logo-based favicon and Apple touch icon

## 📧 Contact

App users can reach us through the Help or Feedback option inside each app, or through the support link on the app's App Store / Google Play listing.

---

© 2026 Zen Codeworks LLC
