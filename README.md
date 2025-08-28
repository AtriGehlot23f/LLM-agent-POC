# LLM Agent Proof-of-Concept (POC): Browser-Based Multi-Tool Reasoning

This project is a minimal JavaScript-based browser agent that demonstrates reasoning and dynamic multi-tool calling, inspired by modern LLM-powered agents.

## ✨ Features

- **Conversational LLM Agent** UI in the browser
- **OpenAI Function Calling** support (requires your API key)
- **Google Search Snippet** tool (mocked for demo)
- **AI Pipe proxy API** tool (mocked for demo)
- **In-browser JS code execution** (sandboxed)
- **Model Picker** and error alerts via [Bootstrap](https://getbootstrap.com/)
- Clean, simple, and easily hackable codebase

---

## ⚙️ How to Run

1. **Clone or Download the Repo:**
   - Click “Code” > “Download ZIP” (or use `git clone`).

2. **Open `index.html` in your Browser:**
   - Double-click `index.html` or open with Chrome/Firefox/Edge.

3. **Insert Your OpenAI API Key:**
   - Open `index.html` in a text editor.
   - Find this line near the top:
     ```
     const openAIKey = 'enter your api key here';
     ```
   - Replace the value with your key (keep it secret and **never commit your key!**).

4. **Try Example Commands:**
   - `search climate change`
   - `aipipe demo_task`
   - `run code 5 * (3+2)`

---

## 🛠️ Project Structure

- `index.html` — All main app logic & UI (client-side only).
- No backend needed; 100% browser-based.
- All tool integrations mocked, easy to swap in real APIs later.

---

## 📋 Requirements

- Browser with JavaScript enabled
- Your own [OpenAI API key](https://platform.openai.com/account/api-keys) (for LLM features)
- Internet access (to reach OpenAI endpoints)

---

## ❗ Important Security Note

- This project does **not** include an OpenAI API key for security.
- *You must add your own key in `index.html`.*
- **Never upload or share your real key publicly.**
- If a key is missing, the app will display an error and not run.

---



## 📝 Assignment Notes

- This codebase directly implements the reasoning loop and tool-calling POC as described in the assignment doc.
- Reviewer can provide their own API key for a live demo, or inspect the code for structure and clarity.
- Includes all UI/UX requirements: conversation window, Bootstrap alerts, model picker, clear error handling.

---

## 🪪 License

This project is open-sourced under the MIT License.  
See `LICENSE` for details.

---



*Developed for academic demonstration purposes. No API keys or paid usage included by default.*
