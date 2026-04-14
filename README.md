# Modern Portfolio Website

A professional, clean, and responsive personal portfolio website built with HTML5, CSS3, JavaScript, and PHP.

## 📁 Project Structure

```
portfolio/
│
├── index.html          # Main HTML structure
├── style.css           # All styling and responsive design
├── script.js           # JavaScript animations and interactions
├── contact.php         # PHP form handler
├── messages.txt        # Log file for contact form submissions (auto-created)
└── README.md           # This file
```

## 🚀 Features

### Sections Included
1. **Navigation Bar** - Sticky header with smooth scrolling links
2. **Hero Section** - Eye-catching introduction with typing effect animation
3. **About Section** - Personal background and introduction
4. **Skills Section** - Showcase your skills with animated progress bars
5. **Projects Section** - Display your portfolio projects with cards
6. **Contact Section** - Functional contact form with PHP backend
7. **Footer** - Social links and copyright information

### Key Features
- ✨ **Smooth Animations**: Typing effects, fade-in animations, hover effects
- 📱 **Fully Responsive**: Works perfectly on mobile, tablet, and desktop
- 🎯 **Modern Design**: Clean UI with soft colors and professional styling
- ⚡ **Interactive Elements**: Smooth scrolling, active nav highlighting, hover effects
- 🔐 **Form Validation**: Client-side and server-side validation
- 📧 **Email Integration**: PHP backend for contact form submissions
- 🎨 **Modern CSS**: Flexbox, Grid, and CSS variables for clean code

## 🛠️ How to Use

### 1. Setup Local Server (XAMPP)
- Place the `portfolio` folder in `C:\xampp\htdocs\`
- Start Apache from XAMPP Control Panel
- Open browser and go to: `http://localhost/portfolio`

### 2. Customize Content

#### Edit Your Information (index.html):
- Change "Your Name" to your actual name
- Update the professional title
- Edit the About section with your background
- Add your projects with descriptions
- Update skill percentages

#### Edit Email Address (contact.php):
- Find the line: `$to = 'ishemaryakareraregisog1@gmail.com';`
- This email is already set to Kevin Regis's email
- If you need to change it, replace with your email address

#### Customize Colors (style.css):
- Find the `:root` section at the top
- Change color variables:
  ```css
  --primary-color: #2563eb;        /* Main color */
  --secondary-color: #1e40af;      /* Darker shade */
  --accent-color: #0ea5e9;         /* Accent color */
  ```

### 3. Add Your Projects

In the **Projects Section**, update each project card:
- Replace "Project 1", "Project 2", "Project 3" with your project titles
- Update project descriptions
- Change technology tags to match your tech stack
- Update GitHub and demo links

### 4. Add Your Profile Image

To replace the avatar placeholder with your photo:
- Add an image file (e.g., `avatar.jpg`) to the portfolio folder
- In `index.html`, replace the avatar-placeholder div with:
  ```html
  <img src="avatar.jpg" alt="Profile Picture" class="profile-image">
  ```
- In `style.css`, add styling:
  ```css
  .profile-image {
      width: 300px;
      height: 300px;
      border-radius: 20px;
      object-fit: cover;
      box-shadow: var(--shadow-lg);
  }
  ```

### 5. Update Social Links (Footer)

In the footer section, update the social links:
```html
<a href="https://github.com/yourusername" class="social-link">GitHub</a>
<a href="https://linkedin.com/in/yourusername" class="social-link">LinkedIn</a>
<a href="https://twitter.com/yourusername" class="social-link">Twitter</a>
<a href="mailto:your-email@example.com" class="social-link">Email</a>
```

## 📧 Contact Form Setup

### Important: Email Configuration

The contact form requires PHP Mail to be configured on your server.

**For XAMPP Users:**

1. Open `C:\xampp\php\php.ini`
2. Find the `[mail function]` section
3. Configure SMTP (Gmail example):
   ```ini
   SMTP = smtp.gmail.com
   smtp_port = 587
   sendmail_from = your-email@gmail.com
   ```

4. For Gmail, you may need to use an App Password (not your regular password)
   - Enable 2-Factor Authentication on your Google Account
   - Generate an App Password
   - Use this password in php.ini

**Alternative: Testing Without Email**
- The form will still validate and show success message
- Messages are logged to `messages.txt` file
- Check this file to see form submissions

## 🎨 Color Palette

- **Primary Blue**: #2563eb (Main CTAs and highlights)
- **Dark Blue**: #1e40af (Darker shades on hover)
- **Cyan**: #0ea5e9 (Accent color)
- **Background**: #f8fafc (Light gray)
- **Text Dark**: #1e293b (Main text)
- **Text Light**: #64748b (Secondary text)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above (full layout)
- **Tablet**: 480px - 768px (optimized grid)
- **Mobile**: Below 480px (single column layout)

## 🔧 JavaScript Features

### Animations Included:
1. **Typing Effect** - Name appears with typing animation
2. **Fade-in Effects** - Elements fade in on page load
3. **Progress Bar Animation** - Skills animate when scrolled into view
4. **Hover Effects** - Smooth transitions on all interactive elements
5. **Smooth Scrolling** - Navigation links scroll smoothly to sections
6. **Active Link Highlighting** - Current section is highlighted in nav

### Form Handling:
- Real-time validation
- Success message display
- Error handling
- Auto-reset after submission

## 📝 File Descriptions

### index.html
- HTML5 semantic structure
- All sections and content
- Form elements
- Navigation and footer

### style.css
- 800+ lines of modern CSS
- CSS variables for easy customization
- Flexbox and Grid layouts
- Responsive media queries
- Animations and transitions
- Professional color scheme

### script.js
- Typing effect animation
- Smooth scrolling navigation
- Active link highlighting
- Progress bar animations on scroll
- Form submission handling
- Intersection Observer for lazy animations

### contact.php
- Form validation (server-side)
- Email sending via PHP Mail
- Data sanitization to prevent injection
- Message logging to file
- Error handling

## ⚙️ Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔐 Security Notes

- Input validation and sanitization implemented
- Protection against email injection
- CSRF is recommended for production
- Use HTTPS in production

## 💡 Tips for Customization

1. **Keep it Simple**: Don't overload with too much information
2. **Use Real Content**: Replace placeholder text with your actual information
3. **Add Real Projects**: Show your best work with real descriptions
4. **Professional Photo**: Use a high-quality, professional headshot
5. **Test Everything**: Test all links, forms, and responsive design
6. **Mobile First**: Always check mobile view

## 🚀 Deployment

When ready to go live:

1. Update `contact.php` with your real email
2. Configure SMTP settings for email
3. Test the contact form thoroughly
4. Update social media links
5. Deploy to a live server with PHP support
6. Set up HTTPS (SSL certificate)

## 📧 Contact Form Testing

To test locally:
1. Fill out the contact form
2. Check browser console (F12) for any errors
3. Check `messages.txt` file for logged messages
4. If email doesn't work, check PHP error logs: `C:\xampp\logs\`

## 🎓 Learning Resources

- HTML5 Semantics: https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure
- CSS Flexbox: https://css-tricks.com/snippets/css/a-guide-to-flexbox/
- CSS Grid: https://css-tricks.com/snippets/css/complete-guide-grid/
- JavaScript Events: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events
- PHP Mail: https://www.php.net/manual/en/function.mail.php

## 📄 License

Free to use and modify for personal and commercial projects.

---

**Last Updated**: 2026
**Created with**: HTML5, CSS3, JavaScript, PHP
