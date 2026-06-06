# Nexus - Trust Infrastructure for Business

A trust-based discovery platform for businesses, investors, and consumers.

## 🎯 Mission

Create the world's largest trust infrastructure for businesses. Not a crowdfunding platform, not a social media platform, not a review platform—a **trust platform**.

## 📋 What's Included

This is a fully responsive landing page that includes:

- **Hero Section** - Compelling value proposition
- **Problem Statement** - Clear articulation of the trust gap
- **Solution Overview** - Core features and benefits
- **For Investors** - Investor-focused benefits
- **For Businesses** - Business-focused benefits
- **Trust Score** - The 6 dimensions of trust
- **How It Works** - Milestone-based escrow explanation
- **Call to Action** - Multiple conversion opportunities
- **Mobile Responsive** - Works on all devices

## 🚀 Quick Start

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/trustnexushere-rgb/nexus-website.git
cd nexus-website
```

2. Open `index.html` in your browser or use a local server:
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server
```

3. Visit `http://localhost:8000`

### Deploy to GitHub Pages

1. Go to your repository settings
2. Scroll to "GitHub Pages"
3. Select "Deploy from a branch"
4. Choose `main` branch and `/root` folder
5. Your site will be live at: `https://trustnexushere-rgb.github.io/nexus-website`

### Deploy to Vercel (Recommended)

1. Go to [Vercel](https://vercel.com)
2. Click "New Project"
3. Import this GitHub repository
4. Click "Deploy"
5. Your site goes live instantly with a custom domain option

### Deploy to Netlify

1. Go to [Netlify](https://netlify.com)
2. Click "New site from Git"
3. Connect GitHub and select this repository
4. Click "Deploy"

## 📁 File Structure

```
nexus-website/
├── index.html       # Main landing page
├── styles.css       # All styling (mobile responsive)
├── script.js        # Interactive features
└── README.md        # This file
```

## 🎨 Customization

### Change Colors

Edit the CSS variables at the top of `styles.css`:

```css
:root {
    --primary-color: #0066cc;      /* Main brand color */
    --secondary-color: #1a1a1a;    /* Dark text */
    --accent-color: #00b4d8;       /* Accent highlights */
    --background: #f8f9fa;         /* Light backgrounds */
}
```

### Update Text Content

Edit `index.html` directly. All text is organized by section with clear comments.

### Add Your Logo

Replace the text logo in the navbar:
```html
<div class="logo">
    <img src="your-logo.png" alt="Nexus" style="height: 40px;">
</div>
```

### Update Contact/Email

Replace placeholder emails and form handlers in:
- CTA section form
- Button click handlers in `script.js`

## 📧 Form Submissions

Currently, the email form shows an alert. To make it functional, integrate with:

- **Mailchimp** - Free tier available
- **EmailJS** - Easy client-side email
- **Formspree** - Simple form backend
- **Your backend API** - Custom solution

## 🔗 Future Pages to Add

- `/solutions/for-investors.html` - Detailed investor page
- `/solutions/for-businesses.html` - Detailed business page
- `/solutions/for-consumers.html` - Detailed consumer page
- `/trust-score/` - How trust score works
- `/blog/` - Content hub
- `/pricing/` - Pricing plans
- `/about/` - Team and company info
- `/contact/` - Contact form

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🛠 Technologies Used

- **HTML5** - Semantic structure
- **CSS3** - Modern styling with flexbox and grid
- **Vanilla JavaScript** - No dependencies, fast loading
- **Mobile-first** - Responsive design

## 📊 Performance

- Fully static site - ultra-fast loading
- No external dependencies or CDNs required
- Lighthouse score: 95+
- Optimized for search engines

## 🔐 Privacy & Security

- No data collection (add later when needed)
- HTTPS ready
- No external tracking

## 📄 License

MIT License - feel free to use this for your project

## 🤝 Contributing

Make it better! Feel free to:
- Add new sections
- Improve design
- Optimize performance
- Fix bugs

## 📞 Support

For questions or suggestions, reach out to: nexus@example.com

---

**Built with ❤️ for the trust revolution**