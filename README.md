# Foker - Professional Portfolio Template

A modern, responsive portfolio website template built with HTML5, CSS3, and Bootstrap 5.

## Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern UI**: Clean and professional design with smooth animations
- **Bootstrap 5**: Built with the latest Bootstrap framework
- **Font Awesome Icons**: Includes social media and UI icons
- **Multiple Sections**:
  - Hero/Home section with introduction
  - About section with profile image and info
  - Services section showcasing offerings
  - Portfolio gallery
  - Statistics counter
  - Client testimonials

## Project Structure

```
/workspace
├── fokir.html          # Main HTML file
├── README.md           # This file
├── css/
│   ├── bootstrap.min.css  # Bootstrap CSS framework
│   └── fokir.css          # Custom styles
├── js/
│   ├── bootstrap.min.js   # Bootstrap JavaScript
│   └── popper.min.js      # Popper.js dependency
└── images/
    ├── slider-01.jpg      # Hero background
    ├── profile.jpg        # Profile image
    └── ...                # Portfolio and testimonial images
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Installation

1. Clone or download this repository
2. Open `fokir.html` in your web browser
3. For best results, serve the files through a local web server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (npx)
npx http-server

# Using PHP
php -S localhost:8000
```

4. Navigate to `http://localhost:8000/fokir.html`

## Customization

### Colors

Edit the CSS variables in `css/fokir.css`:

```css
:root {
    --primary-color: #ff305b;  /* Change primary accent color */
    --text-white: #fff;
    --border-gray: gray;
}
```

### Content

- **Personal Info**: Edit the name, job title, and bio in `fokir.html`
- **Services**: Modify service titles and descriptions in the Services section
- **Portfolio**: Replace portfolio images in the `images/` folder
- **Social Links**: Update social media links in the About section

### Images

Replace the placeholder images in the `images/` folder with your own:
- `slider-01.jpg` - Hero background (recommended: 1920x1080px)
- `profile.jpg` - Profile photo (recommended: 400x500px)
- `1.jpg` through `6.jpg` - Portfolio items

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## Credits

- [Bootstrap](https://getbootstrap.com/) - CSS Framework
- [Font Awesome](https://fontawesome.com/) - Icon library

## License

This project is open source and available under the MIT License.

## Contributing

Feel free to fork this project and submit pull requests for improvements!
