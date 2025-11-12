# Devadhama Estate Website

A modern, responsive website for Devadhama Estate - Best Homestay near Bangalore.

## Features

- **Booking Form at Top**: Prominent contact/booking form at the top of the page
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Beautiful, clean design with smooth animations
- **Interactive FAQ**: Accordion-style FAQ section
- **Smooth Scrolling**: Navigation with smooth scroll to sections
- **Mobile Menu**: Hamburger menu for mobile devices

## File Structure

```
estate/
├── index.html      # Main HTML file
├── styles.css      # CSS styling
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Setup Instructions

1. **Open the website**: Simply open `index.html` in a web browser
   - Double-click the file, or
   - Right-click and select "Open with" your preferred browser

2. **Local Development Server** (Optional):
   ```bash
   # Using Python 3
   python3 -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```
   Then visit `http://localhost:8000` in your browser

## Customization

### Form Submission
The booking form currently shows an alert on submission. To connect it to a backend:

1. Update the `fetch` call in `script.js` (currently commented out)
2. Replace `/api/booking` with your actual API endpoint
3. Handle the response appropriately

### Images
The website uses Unsplash placeholder images. To use your own images:

1. Replace the image URLs in `index.html` with your image paths
2. Ensure images are optimized for web (recommended: WebP format, compressed)

### Colors
Customize colors by modifying CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2c5530;
    --secondary-color: #4a7c59;
    --accent-color: #8b9a46;
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contact Information

- Phone: +91 9113654694
- Email: info@wanderinglama.com

## License

Copyright © 2022 All Rights Reserved. Devadhama estate
Wandering Lama India Private Limited

