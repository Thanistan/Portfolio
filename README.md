# Professional Portfolio Website - Thanistan

A modern, responsive, and professional portfolio website built with HTML, CSS, and JavaScript.

## Features

- ✨ Modern and clean design
- 📱 Fully responsive (mobile, tablet, desktop)
- 🎨 Smooth animations and transitions
- 🚀 Fast and lightweight
- ♿ Accessible navigation
- 📧 Contact form
- 🎯 Smooth scrolling navigation
- 💫 Interactive skill bars
- 🎭 Project showcase with hover effects
- 📄 Separate pages for each section

## Pages

1. **Home (index.html)** - Eye-catching introduction with photo and call-to-action buttons
2. **About (about.html)** - Personal information, journey, and statistics
3. **Skills (skills.html)** - Technical skills with animated progress bars
4. **Projects (projects.html)** - Portfolio showcase with project cards
5. **Contact (contact.html)** - Contact form and social links

## Setup Instructions

### 1. Add Your Photo

1. Place your professional photo in the `images/` folder
2. Name it `thanistan-photo.jpg` (or update the image paths in HTML files)
3. Recommended size: 800x800px or larger
4. The photo will appear on:
   - Home page hero section
   - About page
   - Contact page

### 2. Personal Information

**Update in all HTML files:**
- Name is already set to "Thanistan" throughout
- Update the job title "Full Stack Developer" if needed
- Modify description texts
- Update email, phone, and location in `contact.html`
- Update social media links in `contact.html`

### 3. About Section

**In `about.html`:**
- Edit the about text content
- Update statistics (Projects Completed, Years Experience, etc.)
- Modify your journey and values sections

### 4. Skills Section

**In `skills.html`:**
- Update skill names and percentages
- Modify skill categories as needed
- Adjust `data-width` attributes for skill bars
- Add or remove skills as needed

### 5. Projects Section

**In `projects.html`:**
- Replace project cards with your actual projects
- Update:
  - Project titles
  - Project descriptions
  - Technologies used
  - Live demo and GitHub links

### 6. Colors & Styling

**In `styles.css`:**
- Modify CSS variables at the top (lines 3-15):
  ```css
  :root {
      --primary-color: #6366f1;
      --secondary-color: #8b5cf6;
      /* ... */
  }
  ```

### 6. Fonts

The website uses Google Fonts (Poppins). To change:
- Update the font link in `index.html` (line 9)
- Update `font-family` in `styles.css` (line 25)

## Publishing

### Option 1: GitHub Pages

1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings > Pages
4. Select the main branch
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 2: Netlify

1. Create an account on [Netlify](https://www.netlify.com)
2. Drag and drop your project folder
3. Your site will be live instantly

### Option 3: Vercel

1. Create an account on [Vercel](https://vercel.com)
2. Import your GitHub repository or upload files
3. Deploy with one click

### Option 4: Traditional Web Hosting

1. Upload all files via FTP to your hosting provider
2. Ensure `index.html` is in the root directory
3. Your site will be accessible via your domain

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## File Structure

```
portfolio/
├── index.html      # Home page
├── about.html      # About page
├── projects.html   # Projects page
├── skills.html     # Skills page
├── contact.html    # Contact page
├── styles.css      # All styling
├── script.js       # JavaScript functionality
├── images/         # Images folder
│   └── thanistan-photo.jpg  # Your photo (add this)
└── README.md       # This file
```

## Tips

1. **Add Your Photo**: Replace the floating shapes in the hero section with your actual photo
2. **Add Project Images**: Add real project screenshots to the project cards
3. **Connect Contact Form**: Integrate with a service like Formspree or EmailJS
4. **Add Analytics**: Include Google Analytics or similar for tracking
5. **SEO**: Update meta tags in the `<head>` section for better SEO

## License

Feel free to use this template for your personal portfolio!

## Credits

- Fonts: [Google Fonts - Poppins](https://fonts.google.com/specimen/Poppins)
- Design: Modern gradient-based design with smooth animations

---

**Need help?** Feel free to customize this template to match your personal brand and style!

