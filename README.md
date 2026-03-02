🎨 JavaScript Background Color Switcher
Welcome to the Background Color Switcher – a fun and interactive mini-project built with vanilla JavaScript, HTML, and CSS. 
Click on any color button and instantly change the background color of the page. Perfect for beginners learning DOM manipulation and event handling! 🚀

Live link:
(https://click-to-change-color.netlify.app/)

✨ Features
🖱️ Click‑based color switching – Five colorful buttons trigger background changes.

🌈 Smooth & instant – No page reload, pure JavaScript updates the style.

🧱 Simple, clean UI – Buttons are styled with CSS and arranged inline.

📱 Responsive layout – Works on desktop and mobile devices.

🔍 Beginner‑friendly code – Easy to read, modify, and extend.

🧠 How It Works
The core logic lives in script.js. Here’s a quick breakdown:

Select elements – querySelectorAll grabs all elements with the class .button. The <body> is also selected.

Loop through buttons – forEach attaches a click event listener to each button.

Check which button was clicked – e.target.id identifies the clicked button by its id.

Update background – body.style.backgroundColor is set to the corresponding color (grey, white, blue, yellow, or purple).

javascript
// Example snippet
buttons.forEach(button => {
  button.addEventListener('click', (e) => {
    if (e.target.id === 'grey') {
      document.body.style.backgroundColor = 'grey';
    }
    // ... other colors
  });
});
🛠️ Technologies Used
https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white HTML5 – Page structure.

https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white CSS3 – Styling the buttons and layout.

https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black JavaScript (ES6) – Event handling and DOM manipulation.

📂 File Structure
text
📦 background-color-switcher
├── 📄 index.html         # Main HTML page
├── 📄 style.css          # All styling rules
├── 📄 script.js          # JavaScript logic
├── 📄 README.md          # You are here!
└── 🖼️ screenshot.png     # (Optional) Project preview
🚀 How to Use
Clone the repository

bash
git clone https://github.com/your-username/background-color-switcher.git
Navigate into the folder

bash
cd background-color-switcher
Open index.html in your browser
Double‑click the file or use a live server extension in VS Code.

Click the colored circles and watch the background change! 🎉

💡 Possible Enhancements
Add more colors or a custom color picker. 🎨

Animate the color transition. ✨

Display the current color name or hex code. 📋

Add a “random” button that picks a random color. 🎲

Store the selected color in localStorage so it persists after refresh. 💾

🤝 Contributing
Contributions, issues, and feature requests are welcome!
Feel free to check the issues page.

Fork the project.

Create your feature branch (git checkout -b feature/AmazingFeature).

Commit your changes (git commit -m 'Add some amazing feature').

Push to the branch (git push origin feature/AmazingFeature).

Open a Pull Request.

📄 License
Distributed under the MIT License. See LICENSE for more information.

🙏 Acknowledgements
Inspired by classic JavaScript mini‑projects.

Icons from emojipedia and shields.io for badges.

Happy Coding! 👨‍💻👩‍💻
If you like this project, give it a ⭐ on GitHub!
