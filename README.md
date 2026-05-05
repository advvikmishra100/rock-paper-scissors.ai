## 🧠 How the AI Works
The "Neural" aspect of this project is powered by a **Frequency Analysis Algorithm**. 

1.  **Data Collection:** The script tracks every move the player makes (Rock, Paper, or Scissors).
2.  **Pattern Analysis:** It calculates which move the player chooses most frequently.
3.  **Counter-Strategy:**
    * If the player favors **Rock**, the AI plays **Paper**.
    * If the player favors **Paper**, the AI plays **Scissors**.
    * If the player favors **Scissors**, the AI plays **Rock**.
4.  **Initial Randomness:** To prevent immediate predictability, the AI plays randomly for the first 3 rounds to gather initial data.

## ✨ Features
* **Minimalist UI:** Built with a modern "Glassmorphism" design using CSS backdrop filters.
* **Responsive Design:** Works on desktops and mobile browsers.
* **Dynamic Feedback:** Real-time score tracking and color-coded win/loss indicators.
* **Lightweight:** Zero dependencies. Just vanilla HTML, CSS, and JavaScript.

## 🛠️ Built With
* **HTML5** - Structure
* **CSS3** - Custom properties, Flexbox, and Glassmorphism effects
* **JavaScript (ES6)** - Game logic and pattern recognition algorithm
