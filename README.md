# 🔐 Password Strength Analyzer & Secure Login

A visually stunning, interactive password security tool featuring an animated yeti avatar and a comprehensive password analysis engine. Built with modern web standards and high-performance animations.

## 🌟 Key Features

### 1. Animated Yeti Login (`index.html`)
- **Interactive Avatar**: An animated yeti that follows your cursor as you type your email and covers its eyes when you enter your password.
- **Dynamic Feedback**: The yeti's expression and movements change based on your input validation (e.g., detecting "@" in email).
- **Dark/Light Mode**: Seamless theme switching with persistent user preference.
- **Inline Strength Meter**: A quick 5-segment indicator for immediate password feedback.

### 2. Comprehensive Password Analyzer (`analyzer.html`)
- **Advanced Metrics**: Calculates entropy (bits), character pool size, and estimated crack time based on GPU-level brute-force attacks.
- **Real-time Checks**: 6-point requirement checklist including length, casing, numbers, and special characters.
- **Smart Suggestions**: Contextual tips to improve security (detecting common passwords, repetitive characters, etc.).
- **Security Tools**: Built-in "Show/Hide" toggle and "Copy to Clipboard" functionality.

## 🛠️ Technologies Used

- **HTML5 & CSS3**: Semantic structure and vanilla CSS for a premium, lightweight design.
- **JavaScript (Vanilla)**: Core logic for password analysis and theme management.
- **GSAP (GreenSock Animation Platform)**: Powering the complex yeti animations and SVG morphing.
- **MorphSVGPlugin**: For smooth transitions between avatar expressions and body shapes.
- **Google Fonts**: Inter for crisp, modern typography.

## 📂 Project Structure

```text
BB/
├── index.html       # Main Login page with Yeti avatar
├── analyzer.html    # Detailed Password Strength Analyzer
├── script.js        # GSAP animation logic for the avatar
├── style.css        # Core design tokens and styles
└── README.md        # Project documentation
```

## 🚀 Getting Started

1. **Clone or Download**: Save all files to a local directory.
2. **Launch**: Open `index.html` in any modern web browser.
3. **Experience**:
   - Type in the email field to see the yeti track your cursor.
   - Enter a password to watch the yeti cover its eyes.
   - Click **"Open Password Analyzer"** to deep-dive into your password's security metrics.

## 🛡️ Security Note

This is a front-end demonstration tool. It does not store or transmit any passwords. All calculations are performed locally in the browser to ensure user privacy.

---
*Built with ❤️ for better password security.*
