# 🧮 Advanced Glassmorphism Calculator

A stunning, modern web-based calculator featuring glassmorphism design, smooth animations, and advanced mathematical functions. Built with pure HTML, CSS, and vanilla JavaScript - no dependencies required!

![Calculator Preview](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## ✨ Features

### 🎨 Design
- **Glassmorphism UI** - Frosted glass effect with backdrop blur
- **Animated Gradient Background** - Dynamic blue-to-purple gradient with moving dot pattern
- **Neon Glow Effects** - Glowing text and button shadows
- **Ripple Animations** - Interactive wave effect on button clicks
- **Hover Effects** - Smooth lift animations and color transitions
- **Rotating Border** - Rainbow glow effect on calculator hover
- **Fully Responsive** - Works seamlessly on desktop, tablet, and mobile

### 🔢 Functionality

#### Basic Operations
- Addition (+)
- Subtraction (-)
- Multiplication (×)
- Division (/)
- Decimal support

#### Advanced Functions
- **Square Root (√)** - Calculate square roots
- **Square (x²)** - Square any number
- **Power (xʸ)** - Raise to any power
- **Logarithm (log)** - Base-10 logarithm
- **Percentage (%)** - Convert to percentage

#### Controls
- **AC (All Clear)** - Reset calculator
- **DEL (Delete)** - Remove last digit
- **Full Keyboard Support** - Use your keyboard for faster input

## 🚀 Demo

[Live Demo](#) <!-- Add your GitHub Pages link here -->

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/advanced-calculator.git
```

2. Navigate to the project directory:
```bash
cd advanced-calculator
```

3. Open `index.html` in your browser:
```bash
# On macOS
open index.html

# On Windows
start index.html

# On Linux
xdg-open index.html
```

That's it! No build process or dependencies required.

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `0-9` | Number input |
| `.` | Decimal point |
| `+` `-` `*` `/` | Operations |
| `Enter` or `=` | Calculate result |
| `Backspace` | Delete last digit |
| `Escape` | Clear all |

## 🎯 Usage

### Basic Calculation
1. Click number buttons or use keyboard
2. Select an operation (+, -, ×, /)
3. Enter second number
4. Press `=` or `Enter` to see result

### Advanced Functions
- **Square Root**: Enter number → Click `√`
- **Square**: Enter number → Click `x²`
- **Power**: Enter base → Click `xʸ` → Enter exponent → Press `=`
- **Logarithm**: Enter number → Click `log`
- **Percentage**: Enter number → Click `%`

## 🛠️ Technical Details

### Technologies Used
- **HTML5** - Structure and markup
- **CSS3** - Styling with advanced effects:
  - Glassmorphism with `backdrop-filter`
  - CSS Grid for button layout
  - Keyframe animations
  - Gradient backgrounds
  - Box shadows and transforms
- **Vanilla JavaScript** - Calculator logic and DOM manipulation

### Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Opera (latest)

**Note**: Requires a browser that supports `backdrop-filter` for glassmorphism effect.

## 📁 Project Structure

```
advanced-calculator/
│
├── index.html          # Main HTML file with embedded CSS and JS
└── README.md          # Project documentation
```

## 🎨 Customization

### Changing Colors
Edit the gradient values in the CSS:

```css
/* Background gradient */
background: linear-gradient(135deg, #1e3c72 0%, #2a5298 50%, #7e22ce 100%);

/* Button gradients */
.operator {
    background: linear-gradient(135deg, #ff6b9d 0%, #c06c84 100%);
}
```

### Adjusting Animations
Modify animation duration and timing:

```css
@keyframes floatIn {
    /* Customize animation keyframes */
}

button {
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Rudra Narayan Mishra
- GitHub: [@RudraNarayanMishra2142](https://github.com/RudraNarayanMishra2142)
- Linkedin: [@RudraNarayanMishra](www.linkedin.com/in/rudra-narayan-mishra-079137261)

## 🌟 Acknowledgments

- Inspired by modern glassmorphism design trends
- Built with passion for clean, functional UI/UX

## 📸 Screenshots

### Desktop View
<!-- Add screenshot here -->

### Mobile View
<!-- Add screenshot here -->

---

⭐ Star this repository if you find it helpful!

**Made with ❤️ and lots of CSS**
