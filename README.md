# Fresh Harvest Organics - Organic Farm Website

A modern, responsive website for Fresh Harvest Organics - showcasing organic farm products, farm story, and providing easy contact options for customers.

## 🌱 Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with fresh green and orange color scheme
- **Smooth Navigation**: Sticky header with smooth scrolling to sections
- **Product Showcase**: Display of 6 product categories with detailed information
- **Image Gallery**: Visual showcase of farm life (with placeholder images)
- **Contact Form**: Fully functional contact form with validation
- **Interactive Elements**: Hover effects, animations, and smooth transitions
- **Newsletter Signup**: Footer newsletter subscription form

## 📁 Project Structure

```
fresh-harvest-organics/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling and responsive design
├── js/
│   └── script.js       # Interactive functionality
├── images/             # Folder for your farm images (currently empty)
└── README.md           # This file
```

## 🚀 Getting Started

### Option 1: Open Directly in Browser
1. Navigate to the `fresh-harvest-organics` folder
2. Double-click on `index.html` to open it in your default browser

### Option 2: Use Live Server (Recommended for Development)
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Option 3: Use Python HTTP Server
```bash
cd fresh-harvest-organics
python -m http.server 8000
# Then open http://localhost:8000 in your browser
```

## 🎨 Color Scheme

- **Primary Green**: #4CAF50 - Main brand color
- **Dark Green**: #2E7D32 - Accents and hover states
- **Primary Orange**: #FF9800 - Call-to-action buttons
- **White**: #FFFFFF - Clean backgrounds
- **Gray Tones**: Various shades for text and backgrounds

## 📱 Sections

1. **Header & Navigation**
   - Sticky navigation bar
   - Mobile-responsive hamburger menu
   - Smooth scroll to sections

2. **Hero Section**
   - Eye-catching introduction
   - Call-to-action buttons
   - Animated scroll indicator

3. **About Section**
   - Farm story and mission
   - Key features (100% Organic, Locally Grown, Sustainable)
   - Placeholder for farm image

4. **Products Section**
   - 6 product categories:
     - Fresh Vegetables
     - Organic Fruits
     - Dairy Products
     - Farm Eggs
     - Grains & Herbs
     - Honey & Preserves

5. **Gallery Section**
   - 6 placeholder images for farm photos
   - Hover effects
   - Click functionality (shows alert - can be extended to lightbox)

6. **Contact Section**
   - Contact information (address, phone, email, hours)
   - Contact form with validation
   - Fields: Name, Email, Phone, Subject, Message

7. **Footer**
   - Quick links
   - Product links
   - Newsletter signup
   - Social media links
   - Copyright information

## 🔧 Customization Guide

### Adding Real Images

1. **Farm Photos**: Add your images to the `images/` folder
2. **Update Gallery**: Replace placeholder divs in `index.html` with:
   ```html
   <div class="gallery-item">
       <img src="images/your-image.jpg" alt="Description">
   </div>
   ```
3. **Hero Background**: Add a hero image in CSS:
   ```css
   .hero {
       background-image: url('../images/hero-bg.jpg');
       background-size: cover;
   }
   ```

### Updating Content

- **Farm Name**: Search and replace "Fresh Harvest Organics" in `index.html`
- **Contact Info**: Update address, phone, email in the Contact section
- **Products**: Modify product cards in the Products section
- **About Story**: Edit the text in the About section

### Changing Colors

Edit the CSS variables in `css/styles.css`:
```css
:root {
    --primary-green: #4CAF50;
    --primary-orange: #FF9800;
    /* Add your custom colors */
}
```

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📧 Contact Form

The contact form includes:
- Client-side validation
- Required fields: Name, Email, Subject, Message
- Optional field: Phone
- Success message on submission
- Form reset after submission

**Note**: This is a front-end only implementation. To actually send emails, you'll need to:
1. Set up a backend server (Node.js, PHP, etc.)
2. Use a service like EmailJS, Formspree, or Netlify Forms
3. Configure SMTP settings

## 🎯 Future Enhancements

Consider adding:
- [ ] Real image gallery with lightbox
- [ ] Blog section for farming tips
- [ ] Online ordering system
- [ ] Customer testimonials
- [ ] Farm tour booking system
- [ ] Seasonal product updates
- [ ] Recipe section
- [ ] Farm events calendar

## 📝 License

This website template is free to use and modify for your organic farm business.

## 🤝 Support

For questions or customization help, feel free to reach out!

---

**Built with ❤️ for Fresh Harvest Organics**

*Cultivating Health, Nurturing Nature* 🌱