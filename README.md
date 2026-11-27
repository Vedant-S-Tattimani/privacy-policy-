# Gandalf the Red 🧙‍♂️📜  
*“You shall not pass... without reading the privacy policy.”*

**Gandalf the Red** is a browser extension that helps you avoid unknowingly selling your soul in the terms and conditions.  
With the wisdom of wizards and some help from AI, it automatically detects privacy policies and terms of service, analyzes their risks, and delivers verdicts in a Middle-earth–themed interface.

![Gandalf the Red Banner](https://i.postimg.cc/X7SMtN5f/lol.gif)

---

## ✨ Features

- 🔍 **Automatic Detection**: Finds privacy policies and terms of service on any website you visit  
- 🧠 **AI-Powered Analysis**: Evaluates legal documents and assigns letter grades (A–E)  
- 🌍 **Middle-earth Visuals**: Magical glowing indicators in a LOTR-inspired UI  
- ⚖️ **Clause Breakdowns**: Highlights both “Pro” and “Con” legal clauses  
- 📖 **Simple Language**: Translates legalese into plain English  
- 🧙‍♂️ **Gandalf Vibes**: Includes reactions, phrases, and references straight from the Grey Wizard himself (well, sort of)

---

## 🧪 How It Works

1. Visit a website — Gandalf scans for Privacy Policy or Terms of Service links  
2. Documents are analyzed using an AI model (OpenAI, Groq or NVIDIA)  
3. A subtle alert pops up when results are ready  
4. Click the alert to reveal the full verdict:  
   - Letter grade  
   - Pro/Con clauses  
   - Plain-English explanations  
5. Make wiser choices (without needing to scroll through 20 pages of legalese)

---

## 🧾 Grade System

| Grade | Meaning                                         | Gandalf's Response           |
|-------|--------------------------------------------------|------------------------------|
| A     | Very Good (transparent, respects user rights)    | “Gandalf Smiles Upon You”    |
| B     | Good (minor issues, mostly user-friendly)        | “Second Breakfast Approved”  |
| C     | Average (some mildly problematic clauses)         | “Proceed with Caution”       |
| D     | Poor (many concerning or vague clauses)           | “The Eye of Sauron Watches”  |
| E     | Very Poor (major rights/privacy concerns)         | “YOU SHALL NOT PASS”         |

---

## 🛠 Installation

1. [Download this repository](#) and extract it  
2. Open Chrome and go to `chrome://extensions/`  
3. Enable **Developer Mode** (toggle in top-right)  
4. Click **Load Unpacked** and select the `src/` folder  
5. Gandalf the Red will now appear in your browser toolbar, ready to guard your data

---

## ⚙️ Technical Details

- **Frontend**: HTML, CSS, JavaScript  
- **Backend**: Node.js with Express  
- **AI Integration**: Any OpenAI-compatible API (OpenAI, Groq, NVIDIA)  
- **Privacy**: All analysis is done in-session; no data is stored or shared

---

## 🧑‍💻 Development

### Requirements:
- Node.js
- npm

### Setup:
1. Install backend dependencies:
   ```bash
   cd backend
   npm install
   ```
2. Create `backend/.env` (copy `backend/.env.example`), pick a provider and set its key.
   OpenAI, Groq and NVIDIA are supported:
   ```
   AI_PROVIDER=groq          # openai | groq | nvidia
   GROQ_API_KEY=gsk_...      # or OPENAI_KEY / NVIDIA_API_KEY
   # AI_MODEL=...            # optional model override
   ```
3. Run the backend server (listens on http://localhost:3000):
   ```bash
   npm start
   ```

3. Load the extension:
- Go to `chrome://extensions/`
- Enable Developer Mode
- Click **Load Unpacked**
- Select the `src/` directory

---

## 🙌 Credits

Built with love and sarcasm

By [Vedant S Tattimani](https://github.com/Vedant-S-Tattimani)

Because even wizards care about digital rights. <3

<a href="https://www.flaticon.com/free-icons/witch-hat" title="witch hat icons">Witch hat icons created by Luvdat - Flaticon</a>

---

## 📜 Disclaimer

> **Disclaimer:**  
> This project was developed for a hackathon and is intended for educational, non-commercial, and demonstrative purposes only.  
> It contains parody content and fan-inspired references not affiliated with or endorsed by J.R.R. Tolkien, Middle-earth Enterprises, or Warner Bros.  
> All meme GIFs and quotes are used under *fair use* for satire, commentary, and parody.  
>  
> *If the Dark Lord of Legal Notices comes knocking, we shall respectfully remove any infringing content.*

---

## 🪪 License

MIT License – See [LICENSE](./LICENSE) for full details.
