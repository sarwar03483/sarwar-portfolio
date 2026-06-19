# Md Golam Sarwar - Portfolio Website

A modern, professional portfolio website showcasing data analytics, AI, and supply chain expertise.

## Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern Aesthetics** - Clean, minimalist design with smooth animations
- **Project Showcase** - Detailed presentation of key projects and accomplishments
- **Skills Section** - Comprehensive display of technical skills and expertise
- **Experience Timeline** - Visual representation of professional journey
- **Contact Integration** - Easy ways to connect via email, LinkedIn, and GitHub

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with gradients, animations, and responsive design
- **JavaScript** - Interactive features and smooth scrolling
- **No Dependencies** - Pure vanilla implementation for optimal performance

## File Structure

```
.
├── index.html       # Main HTML file
├── styles.css       # All styling
├── script.js        # Interactive features
├── README.md        # This file
└── .gitignore       # Git ignore rules
```

## Getting Started

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/SARWAR03483/sarwar-portfolio.git
   cd sarwar-portfolio
   ```

2. Open in a local server (recommended):
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Python 2
   python -m SimpleHTTPServer 8000
   
   # Using Node.js (with http-server)
   npx http-server
   ```

3. Visit `http://localhost:8000` in your browser

### Direct Opening

You can also open `index.html` directly in your browser, though some features work better with a local server.

## Deployment on GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and log in
2. Click the "+" icon and select "New repository"
3. Name it: `sarwar-portfolio` (or your preferred name)
4. Choose "Public" visibility
5. Click "Create repository"

### Step 2: Push Code to GitHub

```bash
cd /path/to/sarwar-portfolio

# Initialize git if not already done
git init

# Add all files
git add .

# Commit
git commit -m "Initial portfolio commit"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/sarwar-portfolio.git

# Push to main branch
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings"
3. Scroll to "Pages" section
4. Under "Source", select "Deploy from a branch"
5. Select "main" branch and "/ (root)" folder
6. Click "Save"

### Step 4: Access Your Live Website

Your portfolio will be live at:
```
https://YOUR_USERNAME.github.io/sarwar-portfolio
```

(Replace `YOUR_USERNAME` with your actual GitHub username)

## Customization

### Update Personal Information

Edit `index.html` and update:
- Name and title
- Professional summary
- Project details
- Contact information
- Social media links

### Modify Colors

Edit the CSS variables in `styles.css`:
```css
:root {
    --primary: #1e40af;        /* Main brand color */
    --accent: #06b6d4;         /* Accent color */
    --text-dark: #0f172a;      /* Dark text */
    --text-light: #64748b;     /* Light text */
    /* ... more colors */
}
```

### Add More Projects

Add new project cards in the Projects section of `index.html`:
```html
<div class="project-card">
    <div class="project-header">
        <h3>Your Project Title</h3>
        <span class="tech-badge">Technology</span>
    </div>
    <p class="project-description">Description here...</p>
    <ul class="project-highlights">
        <li>Achievement 1</li>
        <li>Achievement 2</li>
    </ul>
</div>
```

## Performance

- **No external dependencies** - Faster load times
- **Optimized CSS** - Minimal file size
- **Vanilla JavaScript** - No framework overhead
- **Mobile-first responsive design** - Great on all devices

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## SEO Optimization

The portfolio includes:
- Semantic HTML5 markup
- Meta descriptions
- Proper heading hierarchy
- Mobile-responsive viewport settings

## License

This portfolio is open source and available under the MIT License.

## Contact

- **Email**: golam03483@gmail.com
- **LinkedIn**: linkedin.com/in/sarwar
- **GitHub**: github.com/SARWAR03483

---

Built with care and modern web technologies. Last updated: 2025
