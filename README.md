# Bento Grid Layout

A modern, responsive bento grid layout built with pure HTML and CSS. No frameworks, no dependencies - just clean, custom code.

## 🎨 Preview

![Bento Grid Preview](./preview.png)

## ✨ Features

- **Pure CSS Grid**: Built entirely with CSS Grid Layout
- **Fully Responsive**: Adapts beautifully to all screen sizes
- **No Dependencies**: Zero frameworks or libraries needed
- **Modern Design**: Clean, minimalist aesthetic inspired by bento box layouts
- **Customizable**: Easy to modify colors, spacing, and grid structure
- **Lightweight**: Minimal code footprint for fast loading

## 🚀 Demo

[View Live Demo](#) *(Add your live demo link here)*

## 🛠️ Technologies Used

- HTML5
- CSS3 (Grid Layout, Flexbox, Custom Properties)

## 📁 Project Structure

```
bento-grid/
│
├── index.html          # Main HTML file
├── styles.css          # CSS styles and grid layout
├── assets/            
│   └── images/         # Project images
├── preview.png         # Preview screenshot
└── README.md          # Documentation
```

## 🎯 Key Concepts Demonstrated

- **CSS Grid Layout**: Advanced grid techniques including grid-template-areas
- **Responsive Design**: Mobile-first approach with media queries
- **CSS Custom Properties**: Using CSS variables for easy theming
- **Semantic HTML**: Clean, accessible markup structure
- **Modern CSS Features**: Using modern selectors and properties

## 💻 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A code editor (VS Code, Sublime Text, etc.)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/yourusername/bento-grid.git
   ```

2. Navigate to the project directory
   ```bash
   cd bento-grid
   ```

3. Open `index.html` in your browser
   ```bash
   # On Mac
   open index.html
   
   # On Windows
   start index.html
   
   # On Linux
   xdg-open index.html
   ```

Or simply drag and drop the `index.html` file into your browser.

## 🎨 Customization

### Changing Colors

Edit the CSS custom properties in `styles.css`:

```css
:root {
  --primary-color: #your-color;
  --secondary-color: #your-color;
  --background-color: #your-color;
  --text-color: #your-color;
}
```

### Modifying Grid Layout

Adjust the grid structure by editing the grid-template properties:

```css
.bento-grid {
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: auto;
  gap: 1rem;
}
```

### Responsive Breakpoints

Customize breakpoints in the media queries to match your needs:

```css
@media (max-width: 768px) {
  /* Tablet styles */
}

@media (max-width: 480px) {
  /* Mobile styles */
}
```

## 📱 Responsive Behavior

- **Desktop (1200px+)**: Full grid layout with all sections visible
- **Tablet (768px - 1199px)**: Adjusted grid with responsive columns
- **Mobile (< 768px)**: Single column stack for optimal mobile viewing

## 🎓 Learning Resources

This project is great for learning:
- CSS Grid fundamentals
- Responsive design techniques
- Modern CSS best practices
- Layout composition

### Helpful Links
- [CSS Grid Guide - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)
- [A Complete Guide to Grid - CSS Tricks](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Responsive Design Principles](https://web.dev/responsive-web-design-basics/)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/yourusername/bento-grid/issues).

### How to Contribute

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**ojikutu abdullai**

- GitHub: [@yourusername](https://github.com/ABDULLAIOJIKUTU)


## 🙏 Acknowledgments

- Inspired by modern bento box UI designs
- Thanks to the CSS Grid community for amazing resources
- Icons from [mention if you used any]

## 📸 Screenshots

### Desktop View
![Desktop](./screenshots/desktop.png)

### Tablet View
![Tablet](./screenshots/tablet.png)

### Mobile View
![Mobile](./screenshots/mobile.png)

---

⭐ If you found this project helpful, please give it a star!

Made with ❤️ and CSS Grid
