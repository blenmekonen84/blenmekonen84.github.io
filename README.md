# Blen Mekonen - Personal Portfolio Website

A modern, responsive portfolio website built with vanilla HTML, CSS, and JavaScript. Features a professional design with dark mode support, smooth animations, and interactive elements.

## Features

✨ **Key Features:**
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- **Dark Mode** - Toggle between light and dark themes with persistent storage
- **About Section** - Bio, interests, and technical skills display
- **Projects Showcase** - Highlight your work with project cards and tags
- **Experience Timeline** - Professional timeline of work experience
- **Contact Form** - Integrated contact form for inquiries
- **Social Links** - Connect via GitHub, LinkedIn, and Twitter
- **Interactive Elements**:
  - Smooth scrolling navigation
  - Mobile hamburger menu
  - Animated project cards
  - Hover effects and transitions
  - Scroll-to-top button
  - Button ripple effects
- **Keyboard Shortcuts**:
  - `Ctrl/Cmd + Shift + D` - Toggle dark mode
  - `Ctrl/Cmd + Home` - Scroll to top

## File Structure

```
blenmekonen/
├── index.html          # Main HTML file with all sections
├── styles.css          # Responsive CSS styling and dark mode
├── script.js           # JavaScript for interactivity
├── README.md           # This file
└── .gitignore          # Git ignore file
```

## Sections

### 1. Navigation Bar
- Sticky navigation with smooth scrolling links
- Mobile-responsive hamburger menu
- Dark mode toggle button
- Current page indicator

### 2. Hero Section
- Personalized greeting and subtitle
- Brief description of your professional focus
- Call-to-action buttons (View Work, Get in Touch)
- Animated placeholder for profile image

### 3. About Me
- Professional bio
- Interests and goals
- Technical skills organized by proficiency level
- Clean skill tag display

### 4. Projects
- Grid layout of project cards
- Project descriptions and highlights
- Technology tags for each project
- Hover animations

### 5. Experience
- Timeline view of work experience
- Job titles, dates, and descriptions
- Visual timeline marker

### 6. Contact
- Contact information cards
- Functional contact form
- Social media links
- Form validation and feedback

### 7. Footer
- Copyright information
- Built with technologies note

## Customization

### Update Personal Information
Edit `index.html` and replace:
- Your name and title in the hero section
- Bio and interests in the about section
- Technical skills in the skills grid
- Projects with your actual work
- Experience timeline entries
- Contact information and social links

### Customize Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #8B6F47;      /* Main brand color */
    --secondary-color: #D4A574;    /* Accent color */
    --accent-color: #E8D5C4;       /* Light accent */
    --dark-bg: #1a1a1a;            /* Dark mode background */
    /* ... other colors ... */
}
```

### Add Your Photo
Replace the placeholder image:
1. Create an `assets/images/` folder
2. Add your profile photo (e.g., `profile.jpg`)
3. Update the `.image-placeholder` div in HTML with an `<img>` tag:
```html
<div class="hero-image">
    <img src="assets/images/profile.jpg" alt="Blen Mekonen" class="profile-photo">
</div>
```

### Connect Social Links
Update the social media links in the footer:
```html
<a href="https://github.com/YOUR_USERNAME" target="_blank">GitHub</a>
<a href="https://linkedin.com/in/YOUR_PROFILE" target="_blank">LinkedIn</a>
<a href="https://twitter.com/YOUR_USERNAME" target="_blank">Twitter</a>
```

## GitHub Pages Deployment

### Setup Instructions

1. **Create a GitHub Repository**
   - Go to [GitHub](https://github.com)
   - Create a new repository named `blenmekonen` (or your username)
   - Initialize with README (optional)

2. **Push Your Code**
   ```bash
   # Navigate to your project folder
   cd path/to/blenmekonen
   
   # Initialize git repository (if not already done)
   git init
   
   # Add all files
   git add .
   
   # Commit changes
   git commit -m "Initial portfolio commit"
   
   # Add remote repository
   git remote add origin https://github.com/YOUR_USERNAME/blenmekonen.git
   
   # Push to GitHub
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Navigate to **Settings** → **Pages**
   - Under "Source", select `main` branch
   - Click "Save"
   - Your site will be published at: `https://YOUR_USERNAME.github.io/blenmekonen/`

### For User/Organization Pages
If you want your portfolio at `https://YOUR_USERNAME.github.io/`:
1. Create a repository named `YOUR_USERNAME.github.io`
2. Push your files to the `main` branch
3. Your site will be automatically published

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

- Optimize images to reduce file size
- Use modern image formats (WebP when possible)
- Minimize CSS and JavaScript files for production
- Consider adding a service worker for offline support

## SEO Optimization

To improve search engine visibility:

1. Update the `<title>` tag with your name and profession
2. Add meta description in `<head>`:
   ```html
   <meta name="description" content="Blen Mekonen's portfolio - ECE Student at Carnegie Mellon">
   ```
3. Add relevant keywords in content
4. Keep URLs semantic and descriptive
5. Ensure mobile responsiveness (already done!)

## Contact Form Integration

The contact form currently logs to console. To actually send emails, you can:

1. **Use Formspree** (Free tier available)
   - Go to [formspree.io](https://formspree.io)
   - Create account and form
   - Replace form `action` attribute

2. **Use EmailJS** (No backend required)
   - Set up service at [emailjs.com](https://emailjs.com)
   - Add EmailJS script and configuration to `script.js`

3. **Use Backend Service**
   - Set up your own server/API
   - Update form submission in `script.js` to POST to your endpoint

## Keyboard Shortcuts

- **Ctrl/Cmd + Shift + D** - Toggle dark mode
- **Ctrl/Cmd + Home** - Scroll to top
- **Tab** - Navigate through interactive elements

## License

Feel free to use this template for your personal portfolio. Consider crediting the original creator if you share it.

## Support & Improvements

For questions or suggestions, you can:
- Check the code comments for implementation details
- Review the CSS variables for customization options
- Modify JavaScript functions to add more interactivity

## Version History

- **v1.0** (2026) - Initial release with all core features

---

**Built with ❤️ using HTML, CSS & JavaScript**

Happy sharing! Show the world your amazing work! 🚀
