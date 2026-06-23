# Blung Studio Website

A modern, minimalist website for Blung Studio - a mobile app development studio.

## 🚀 Features

- **Clean Minimalist Design** - Modern, professional aesthetic with orange accent color
- **Fully Responsive** - Works perfectly on mobile, tablet, and desktop
- **Smooth Animations** - Subtle scroll animations and hover effects
- **SEO Optimized** - Proper meta tags, Open Graph, semantic HTML5
- **Fast Loading** - Optimized for performance (under 2 seconds)
- **Accessible** - WCAG compliant with proper ARIA labels

## 📁 Project Structure

```
blung-studio/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript for interactions
├── README.md           # This file
├── logo.svg            # Logo placeholder
├── favicon.ico         # Favicon
└── images/             # Image assets
    ├── my-trail-icon.png
    ├── google-play.svg
    └── rustore.svg
```

## 🎨 Customization

### Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --color-primary: #FF6B35;        /* Main orange color */
    --color-primary-dark: #E55A2B;   /* Darker orange for hover */
    --color-primary-light: #FF8A5C;  /* Lighter orange */
    --color-secondary: #1A1A1A;      /* Dark text color */
    --color-background: #FFFFFF;     /* White background */
    --color-background-alt: #F5F5F5; /* Light gray background */
}
```

### Typography

The site uses **Inter** font from Google Fonts. To change:

1. Update the Google Fonts link in `index.html`
2. Modify `--font-family` in `styles.css`

### Content

Edit the HTML directly in `index.html`:

- **Hero Section**: Change headline and subtitle
- **Apps Section**: Add new app cards
- **About Section**: Update company description
- **Contact Section**: Change email and social links

## 🌐 Deployment to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com)
2. Click **New repository**
3. Name it: `blungstudio.github.io` (for main site) or `blungstudio-website`
4. Make it **Public**
5. Click **Create repository**

### Step 2: Upload Your Files

**Option A: Using GitHub Web Interface**

1. Click **uploading an existing file**
2. Drag and drop all your website files
3. Click **Commit changes**

**Option B: Using Git Command Line**

```bash
# Initialize Git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Blung Studio website"

# Add remote repository
git remote add origin https://github.com/YOUR-USERNAME/blungstudio.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository **Settings**
2. Click **Pages** in the sidebar
3. Under **Source**, select **Deploy from a branch**
4. Under **Branch**, select **main** and **/ (root)**
5. Click **Save**

### Step 4: Access Your Website

Your site will be live at:
- `https://YOUR-USERNAME.github.io/blungstudio.github.io`
- Or `https://YOUR-USERNAME.github.io` if using the special repository name

## 🔗 Custom Domain Setup (Optional)

### Step 1: Buy a Domain

Purchase a domain from a registrar (Namecheap, GoDaddy, Google Domains, etc.)

### Step 2: Configure DNS

Add these DNS records at your registrar:

```
Type    Name    Value
A       @       185.199.108.153
A       @       185.199.109.153
A       @       185.199.110.153
A       @       185.199.111.153
CNAME   www     YOUR-USERNAME.github.io
```

### Step 3: Add CNAME File

Create a file named `CNAME` in your repository with your domain:

```
blungstudio.com
```

### Step 4: Enable HTTPS

1. Go to repository **Settings** → **Pages**
2. Check **Enforce HTTPS**

## 📝 Updating Content

### Adding a New App

1. Copy an existing app card in `index.html`
2. Update the following:
   - App icon image path
   - App name
   - Description
   - Tags (iOS, Android, etc.)
   - Download links
3. Add the app icon to the `images/` folder

### Changing Contact Information

Find and replace in `index.html`:

```html
<!-- Email -->
<a href="mailto:contact@blungstudio.com">contact@blungstudio.com</a>

<!-- Telegram -->
<a href="#">@blungstudio</a>

<!-- Social Links -->
<a href="https://t.me/yourchannel">Telegram</a>
<a href="https://github.com/yourusername">GitHub</a>
<a href="https://vk.com/yourpage">VK</a>
```

### Updating Footer Copyright

```html
<p>&copy; 2026 Blung Studio. All rights reserved.</p>
```

## 🛠️ Development

### Local Development

1. Install [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) for VS Code
2. Right-click `index.html` → **Open with Live Server**
3. Make changes - browser auto-refreshes

### Browser Testing

Test on multiple devices and browsers:
- Chrome, Firefox, Safari, Edge
- Mobile: iOS Safari, Chrome for Android
- Use Chrome DevTools Device Mode

## 📊 Performance Checklist

- [x] CSS variables for easy theming
- [x] Mobile-first responsive design
- [x] Lazy loading for images
- [x] Throttled scroll events
- [x] Semantic HTML5 tags
- [x] Open Graph meta tags
- [x] Proper alt text for images
- [x] No external dependencies (except Google Fonts)
- [x] Clean, minified-ready code

## 📄 License

© 2026 Blung Studio. All rights reserved.

---

**Made with ❤️ by Blung Studio**
