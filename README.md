# 🚀 HTML Modern Portfolio

A one-page **neon glassmorphism portfolio** for a creative developer. ✨ A floating 3D profile photo, a typewriter headline, glass cards, a validated contact form, a newsletter box and a footer with real contact links. The page text is in Uzbek (new Latin alphabet).

One `index.html` file with plain **HTML, CSS and JavaScript**. No build step, no frameworks, no dependencies. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Responsive-yes-4ECDC4.svg?style=for-the-badge" alt="Responsive">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🎨 Customizing](#-customizing)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🌌 **Animated hero** with a moving striped background, a pulsing neon line and a gradient-shifting headline.
- 🖼 **3D profile photo** that floats and tilts on hover.
- ⌨️ **Typewriter effect** that types and deletes roles in a loop: *Dasturçi, Dizayner, Kreativ, Muammo yeçuvçi, Freelancer*.
- 🪟 **Glassmorphism cards** (about, main projects, technologies) that lift and glow on hover.
- 📩 **Contact form** with validation: empty or whitespace-only fields show an error, a valid message shows a thank-you note. Input is written as text, so HTML in the name field is never executed.
- 📰 **Newsletter form** with a browser-checked email field.
- 🔗 **Footer** with quick links to each section, real email, phone and Telegram links, and Instagram, Telegram, X, GitHub, LinkedIn and YouTube buttons.
- ⬆️ **Back-to-top button** that appears after 300 px of scrolling.
- 🧈 **Smooth scrolling** for every in-page link and button.
- 📱 **Responsive** from 390 px phones to wide desktops, with no horizontal scroll.
- 🔒 **Nothing leaves the browser:** the forms are front-end only, no data is sent anywhere.

## 📸 Screenshots

### 🏠 Hero

| First load | Typewriter in action |
| :---: | :---: |
| ![Hero](./screenshots/hero.webp) | ![Hero with the typewriter effect](./screenshots/hero-typing.webp) |

### 🪟 Cards

| About, projects, technologies | Card hover |
| :---: | :---: |
| ![Cards](./screenshots/about.webp) | ![Card hover](./screenshots/card-hover.webp) |

### 📩 Contact form

| Empty | Sent | Validation error |
| :---: | :---: | :---: |
| ![Contact form](./screenshots/contact.webp) | ![Message sent](./screenshots/contact-success.webp) | ![Validation error](./screenshots/contact-error.webp) |

### 🔗 Footer

| Footer | Social button hover |
| :---: | :---: |
| ![Footer](./screenshots/footer.webp) | ![Social hover](./screenshots/footer-social-hover.webp) |

### 🖥 Full page

<details>
<summary>Show the full desktop page</summary>

![Full page](./screenshots/full-desktop.webp)

</details>

### 📱 Tablet and mobile

| Tablet hero | Tablet cards |
| :---: | :---: |
| ![Tablet hero](./screenshots/tablet-hero.webp) | ![Tablet cards](./screenshots/tablet-about.webp) |

| Hero | Cards | Contact | Sent | Footer |
| :---: | :---: | :---: | :---: | :---: |
| ![Mobile hero](./screenshots/mobile-hero.webp) | ![Mobile cards](./screenshots/mobile-about.webp) | ![Mobile contact](./screenshots/mobile-contact.webp) | ![Mobile sent](./screenshots/mobile-contact-success.webp) | ![Mobile footer](./screenshots/mobile-footer.webp) |

## 🧭 How to Use

1. 🖱 Use **Loyihalarim** to jump to the projects card, or **Aloqa** to jump to the contact form.
2. 🐭 Click the mouse icon at the bottom of the hero to scroll down.
3. ✍️ Fill in your name, email and message, then press **Yuboriş**.
4. 📰 Enter an email in the footer and press **Obuna** to subscribe.
5. ⬆️ Press the round arrow in the corner to go back to the top.

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/html-modern-portfolio.git
cd html-modern-portfolio
```

Then open `index.html` in your browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

🌐 **Deploy to GitHub Pages:** push the repo, open *Settings → Pages*, choose the `main` branch and the `/ (root)` folder, then save.

## 🎨 Customizing

- 🖼 **Photo:** change the `src` of the image inside `.profile-img` in `index.html`.
- ⌨️ **Typed roles:** edit the `words` array in the `<script>` block.
- 🎨 **Colors:** the accents are `#ff6b6b` (coral) and `#4ecdc4` (teal); the background gradient is set on `body`.
- 🔗 **Contacts and social links:** edit the footer's *Kontakt* section and the `.social-links` block.

## 🗂 Structure

```text
html-modern-portfolio/
├── index.html      # the whole page: markup, styles and scripts
├── screenshots/    # README images (WebP)
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

| Technology | Used for |
| --- | --- |
| 🧱 HTML5 | Page structure and forms |
| 🎨 CSS3 | Gradients, glassmorphism (`backdrop-filter`), keyframe animations, 3D transforms, grid, media queries |
| ⚙️ JavaScript | Typewriter effect, form handling, back-to-top button, current year |

## 🤝 Contributing

Contributions are welcome! 🎯

1. 🍴 Fork the repository.
2. 🌿 Create a branch: `git checkout -b feature/my-idea`.
3. 💾 Commit your changes: `git commit -m "feat: add my idea"`.
4. 🚀 Push the branch and open a pull request.

💡 Ideas: a real projects section with links, a light theme toggle, an English version of the text.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
