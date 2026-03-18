# 🧠 AutoStudy AI — 12 Month Roadmap

> Read this every morning. Follow it phase by phase. Don't skip ahead.
> Commit to GitHub every single day. Even one line counts.

---

## 📌 Week 0 — Before You Start (Day 1 Setup)

Do all of this on your very first day before writing any code.

**Install these:**
- Python 3.11+ → python.org
- VS Code → code.visualstudio.com
- Git → git-scm.com
- Create a GitHub account → github.com

**Learn only these 4 Git commands for now:**
```
git init
git add .
git commit -m "your message"
git push
```

**Get your free AI API key:**
- Go to → aistudio.google.com
- Create an API key (it's free)
- Save it somewhere safe

**Create your project folder like this:**
```
autostudy-ai/
├── autostudy/
│   └── __init__.py
├── main.py
├── requirements.txt
├── README.md
└── .env
```

**Create the GitHub repo called `autostudy-ai` and make it public immediately.**

> 🔑 Rule: Never commit your API key to GitHub. Add `.env` to `.gitignore`.

---

## 🟢 Phase 1 — The Foundation
### Month 1–2

**🎯 Goal:** Build a working CLI tool. Type a topic → get AI study notes in the terminal.

---

### 📚 Learn These First (Week 1 only, no coding yet)
- Functions and parameters
- `input()` and `print()`
- f-strings
- `import` and how modules work
- `pip install` and virtual environments (`venv`)
- Reading and writing `.txt` files

**Resource:** freeCodeCamp Python Full Course on YouTube (watch first 4 hours only)

---

### 🛠️ Month 1 — What to Build

**Week 1–2: Talk to the AI**

Create a file → `autostudy/ai.py`
- Write a function called `get_notes(topic)`
- It sends a prompt to Gemini API and returns the response
- Prompt to use: *"You are a study assistant. Give me clear, concise bullet-point notes on: {topic}"*
- Print the response in the terminal

Your `main.py` should:
- Ask the user: "Enter a topic:"
- Call `get_notes(topic)`
- Print the result

✅ Test it: type "photosynthesis" — notes should appear in terminal.

---

**Week 3–4: Make it a proper CLI**

`argparse` is built into Python, no install needed.

Add these CLI flags:
- `python main.py --topic "photosynthesis"` → generates notes
- `python main.py --topic "photosynthesis" --save` → saves notes to a `.txt` file

Create `autostudy/saver.py`:
- Write a function `save_to_file(content, filename)`
- It saves the text to `/outputs/filename.txt`

---

### 🛠️ Month 2 — What to Build

**Week 5–6: Quiz Generator**

Create `autostudy/quiz.py`:
- Write a function `get_quiz(topic, num_questions=5)`
- Prompt to use: *"Generate {num_questions} multiple choice questions about {topic}. Format each as: Q: question, A) option, B) option, C) option, D) option, Answer: X"*
- Parse the response and print it cleanly

CLI flag to add: `python main.py --topic "photosynthesis" --mode quiz`

---

**Week 7–8: Flashcard Generator**

Create `autostudy/flashcards.py`:
- Write a function `get_flashcards(topic, num_cards=10)`
- Prompt: *"Generate {num_cards} flashcards about {topic}. Format: FRONT: question | BACK: answer"*
- Save flashcards to a `.txt` file

CLI flag to add: `python main.py --topic "photosynthesis" --mode flashcards`

---

### ✅ Phase 1 Done When:
- [ ] GitHub repo is public with at least 20 commits
- [ ] README explains what the project does and how to run it
- [ ] Notes, quiz, and flashcard generation all work from terminal
- [ ] Outputs save to files
- [ ] API key is in `.env` and never committed to GitHub

### 🧠 Skills You'll Have After Phase 1:
Python functions · REST APIs · File I/O · CLI with argparse · Virtual environments · Git basics

---

## 🔵 Phase 2 — Core Features & Structure
### Month 3–4

**🎯 Goal:** Make the project usable by anyone, not just you. Add config, error handling, and a study plan generator.

---

### 📚 Learn These First
- Python OOP — classes and objects (basics only)
- `try` / `except` for error handling
- `os` and `pathlib` modules
- JSON files — reading and writing
- `python-dotenv` library

---

### 🛠️ Month 3 — What to Build

**Week 9–10: Config System**

Create `autostudy/config.py`:
- A `Config` class that reads settings from `config.json`
- Settings: API key, default number of questions, default save folder, default language
- If `config.json` doesn't exist → create it with default values automatically

Now anyone can customize the tool without touching your code.

---

**Week 11–12: Error Handling**

Right now if the API fails, your program crashes. Fix that everywhere.

Wrap all API calls in `try/except`:
- API key missing → *"API key not found. Run: autostudy config --set-key YOUR_KEY"*
- Internet down → *"Connection failed. Check your internet."*
- Empty topic → *"Please enter a valid topic."*

Create `autostudy/errors.py` with custom exception classes:
- `APIKeyMissingError`
- `EmptyTopicError`

---

### 🛠️ Month 4 — What to Build

**Week 13–14: Study Plan Generator**

Create `autostudy/planner.py`:
- Function `get_study_plan(topic, days=7)`
- Prompt: *"Create a {days}-day study plan for {topic}. For each day: Day number, Focus area, 3 key concepts, 1 practice exercise"*
- Save as a structured JSON file in `/outputs`

CLI flag: `python main.py --topic "machine learning" --mode plan --days 14`

---

**Week 15–16: Session History**

Create `autostudy/history.py`:
- Every time user generates something → save a record to `history.json`
- Record includes: topic, mode, date/time, output filename

Commands to add:
- `python main.py --history` → shows last 10 sessions
- `python main.py --history --clear` → clears all history

---

### ✅ Phase 2 Done When:
- [ ] Config system works and saves to JSON
- [ ] All errors give helpful messages, nothing crashes randomly
- [ ] Study plan generator works
- [ ] Session history is saved and viewable
- [ ] README updated with all new features
- [ ] At least 50 total GitHub commits

### 🧠 Skills You'll Have After Phase 2:
OOP basics · JSON handling · Error handling · pathlib · datetime · Project structure

---

## 🟡 Phase 3 — Document Input
### Month 5–6

**🎯 Goal:** Users upload their own PDF or notes file and get study material from their own content.

---

### 📚 Learn These First
- `PyMuPDF` library (also called `fitz`) for reading PDFs
- String manipulation — splitting and cleaning text
- Chunking long text into smaller pieces
- Basic understanding of token limits in AI APIs

---

### 🛠️ Month 5 — What to Build

**Week 17–18: PDF Reader**

Install: `pip install PyMuPDF`

Create `autostudy/reader.py`:
- `read_pdf(filepath)` → returns all text from a PDF as a string
- `read_txt(filepath)` → returns text from a `.txt` file
- `detect_file_type(filepath)` → returns `"pdf"` or `"txt"` or raises error

✅ Test it: feed any PDF → print the extracted text.

---

**Week 19–20: Smart Chunking**

Problem: A 100-page PDF is too long to send to AI at once (token limits).

Create `autostudy/chunker.py`:
- `chunk_text(text, chunk_size=2000)` → splits text into list of smaller pieces
- `summarize_chunks(chunks)` → sends each chunk to AI → gets summaries → combines into final summary

This pattern is called **map-reduce summarization**. Remember this term, it's used everywhere in real ML.

---

### 🛠️ Month 6 — What to Build

**Week 21–22: Full Document Pipeline**

Connect everything together:

- `python main.py --file "chapter1.pdf" --mode notes` → reads PDF → chunks it → generates notes → saves output
- `python main.py --file "chapter1.pdf" --mode quiz` → same pipeline but generates quiz

**Week 23–24: Progress Bar + Better Output**

Install: `pip install rich tqdm`

- Use `rich` → colorful and formatted terminal output (tables, panels, colors)
- Use `tqdm` → progress bar when processing large documents
- Rewrite all `print()` statements to use `rich`

Your terminal should look professional now, not plain white text.

---

### ✅ Phase 3 Done When:
- [ ] PDF and TXT files can be read and processed
- [ ] Chunking works for large documents (test with 50+ page PDF)
- [ ] Notes, quiz, flashcards all work from file input
- [ ] Terminal output looks clean with `rich`
- [ ] README has a "Usage with files" section
- [ ] At least 80 total GitHub commits

### 🧠 Skills You'll Have After Phase 3:
PDF parsing · Text chunking · Map-reduce pattern · rich · tqdm · Working with large data

---

## 🟠 Phase 4 — Web Interface
### Month 7–8

**🎯 Goal:** Build a browser UI so people who don't know Python can use your tool. This is where your web dev bootcamp connects directly to this project.

---

### 📚 Learn These First
- Flask — routes, templates, `request`, `jsonify`
- HTML forms
- CSS basics (you likely know this from bootcamp already)
- How frontend talks to backend via HTTP — GET and POST
- `fetch()` in JavaScript for async calls

---

### 🛠️ Month 7 — What to Build

**Week 25–26: Flask Backend**

Install: `pip install flask`

Create `web/app.py` with these routes:
- `GET /` → serves the homepage
- `POST /generate` → accepts topic + mode → returns AI output as JSON
- `POST /upload` → accepts a PDF file → processes it → returns output as JSON

New folder structure:
```
autostudy-ai/
├── autostudy/        ← your existing Python toolkit
├── web/
│   ├── app.py
│   ├── templates/
│   │   └── index.html
│   └── static/
│       ├── style.css
│       └── script.js
```

**Week 27–28: Frontend UI**

Build `index.html` with:
- Text input for topic
- Dropdown for mode (Notes / Quiz / Flashcards / Plan)
- File upload button for PDFs
- A "Generate" button
- A results area where output appears below

`script.js`:
- On button click → send `fetch()` POST to `/generate`
- Display the returned JSON in the results area

Use your CSS skills from bootcamp here to make it look good.

---

### 🛠️ Month 8 — What to Build

**Week 29–30: File Upload Flow**

Make the upload work end to end:
- User drags and drops a PDF
- Frontend sends it to `/upload`
- Backend processes it with `reader.py` and `chunker.py`
- Returns result to frontend
- Frontend displays it

Add a loading spinner while waiting for the AI response.

**Week 31–32: Polish + Deploy**

- Add a "Copy to Clipboard" button on results
- Add a "Download as .txt" button
- Make the UI mobile-friendly (responsive CSS)
- Add dark/light mode toggle
- Deploy to **Render.com** (free) → you'll have a live URL to share with anyone

---

### ✅ Phase 4 Done When:
- [ ] Web UI works locally — topic input and file upload both work
- [ ] Deployed online with a live URL
- [ ] Mobile responsive
- [ ] Copy and download buttons work
- [ ] README has a link to the live demo
- [ ] At least 120 total GitHub commits

### 🧠 Skills You'll Have After Phase 4:
Flask · REST API design · HTML forms · JavaScript fetch() · File uploads · Deployment

---

## 🔴 Phase 5 — Smart AI Features (RAG)
### Month 9–10

**🎯 Goal:** Add a "Chat with your notes" feature. User uploads a document, then asks questions about it in plain English. This is real ML engineering.

---

### 📚 Learn These First (spend all of Week 33 on this, no coding)
- What are **embeddings**? → converting text into numbers that capture meaning
- What is a **vector database**? → storing and searching those numbers
- What is **RAG**? → finding relevant chunks, sending them with the question to AI

Watch: "RAG explained" on YouTube. Read the ChromaDB docs. Understand the 3 steps:
1. Split document into chunks
2. Convert chunks to embeddings → store in ChromaDB
3. User asks question → find most relevant chunks → send chunks + question to AI → get answer

**Do not write any code until you understand all 3 steps clearly.**

---

### 🛠️ Month 9 — What to Build

**Week 33: Learn only. No coding.**

**Week 34–35: Build the RAG Engine**

Install: `pip install chromadb sentence-transformers`

Create `autostudy/rag.py`:
- `index_document(filepath)` → reads file → chunks it → creates embeddings → stores in ChromaDB
- `query_document(collection_name, question)` → embeds the question → finds top 3 relevant chunks → sends them with question to AI → returns answer
- `delete_index(collection_name)` → clears stored data

**Week 36: Connect RAG to CLI**

`python main.py --file "chapter1.pdf" --mode chat`
- Indexes the document
- Enters a loop: user types questions → gets answers from that document
- Type `exit` to quit

---

### 🛠️ Month 10 — What to Build

**Week 37–38: Add Chat to Web UI**

Add a new page `/chat`:
- Upload a document
- A chat interface appears (like a messaging app but for your notes)
- User types question → answer appears
- Full conversation history shown on screen
- "Clear chat" button

**Week 39–40: Multi-Document Support**

Let users upload multiple documents and chat across all of them:
- Upload 3 chapters → ask questions that span all 3
- Show which document each answer came from: *"Source: chapter2.pdf"*

---

### ✅ Phase 5 Done When:
- [ ] RAG pipeline works: index → query → answer
- [ ] Chat with document works in CLI
- [ ] Chat UI works in web interface
- [ ] Multi-document chat works
- [ ] Source attribution shown for each answer
- [ ] At least 160 total GitHub commits

### 🧠 Skills You'll Have After Phase 5:
Embeddings · Vector databases · RAG architecture · ChromaDB · Semantic search
*(This is real ML engineering — very few college students know this)*

---

## 🟣 Phase 6 — Polish, Package & Launch
### Month 11–12

**🎯 Goal:** Turn this from a project into a real open source product. Anyone can install it with one command.

---

### 📚 Learn These First
- How PyPI packaging works — `pyproject.toml`
- Writing good documentation
- GitHub Actions — basic CI/CD
- How to write tests with `pytest`
- Open source basics — issues, pull requests, contributing guide

---

### 🛠️ Month 11 — What to Build

**Week 41–42: Write Tests**

Install: `pip install pytest`

Create a `/tests` folder:
- `test_chunker.py` → test that chunking splits text correctly
- `test_saver.py` → test that files are saved and named correctly
- `test_config.py` → test that config loads and saves properly

Run: `pytest` → all tests should pass.

> Note: You don't need to test AI responses (they're random). Test your own logic only.

**Week 43–44: Package for PyPI**

Create `pyproject.toml` — this tells Python how to install your package.

Goal: anyone should be able to run:
```
pip install autostudy-ai
autostudy --topic "gravity" --mode notes
```

Follow the official guide at: packaging.python.org

Publish to **TestPyPI** first (it's a sandbox), then publish to real PyPI.

---

### 🛠️ Month 12 — What to Build

**Week 45–46: GitHub Actions CI/CD**

Create `.github/workflows/test.yml`:
- Every time someone pushes code → GitHub automatically runs `pytest`
- Tests fail → red ❌ on the commit
- Tests pass → green ✅ on the commit

Add a status badge to your README: `![Tests](passing ✅)`

**Week 47–48: Documentation Site + Launch**

Install: `pip install mkdocs mkdocs-material`

Create these doc pages:
- `docs/index.md` → What is AutoStudy AI?
- `docs/installation.md` → How to install
- `docs/usage.md` → All CLI commands with examples
- `docs/api.md` → How to use it as a Python library
- `docs/contributing.md` → How others can contribute

Deploy docs to GitHub Pages (free, automatic).

**🚀 Launch — post everywhere:**
- Reddit: r/Python, r/learnpython, r/artificial
- Dev.to — write a full article: *"I built an open source AI study assistant in Python"*
- Submit to the `awesome-python` GitHub list
- LinkedIn — write a proper post with screenshots

---

### ✅ Phase 6 Done When:
- [ ] `pip install autostudy-ai` works for anyone
- [ ] Tests written and passing
- [ ] GitHub Actions runs tests automatically on every push
- [ ] Documentation site is live on GitHub Pages
- [ ] Posted publicly — real users are using it
- [ ] 200+ total GitHub commits

### 🧠 Skills You'll Have After Phase 6:
PyPI packaging · pytest · GitHub Actions · MkDocs · Open source community management

---

## 📊 Full Skills Map

| Skill | Learned In |
|---|---|
| Python (intermediate) | Phase 1–2 |
| REST APIs | Phase 1 |
| OOP | Phase 2 |
| Error Handling | Phase 2 |
| JSON & Config Systems | Phase 2 |
| PDF Parsing | Phase 3 |
| Flask / Backend | Phase 4 |
| Frontend (HTML/CSS/JS) | Phase 4 |
| Deployment | Phase 4 |
| ML Embeddings & RAG | Phase 5 |
| Vector Databases | Phase 5 |
| Testing with pytest | Phase 6 |
| CI/CD (GitHub Actions) | Phase 6 |
| Open Source Publishing | Phase 6 |

---

## 💼 What Goes on Your Resume

> **AutoStudy AI** — Open Source AI Study Toolkit *(Python, Flask, RAG, ChromaDB, PyPI)*
> Built a full-stack AI-powered study assistant from scratch. Features: PDF ingestion, AI note/quiz/flashcard generation, RAG-based document chat, Flask web interface, and CLI tool. Published on PyPI with 200+ GitHub commits, automated CI/CD, and live documentation site.

---

## 🔑 Golden Rules — Read These Every Week

1. **Commit every day** — even one line. The GitHub streak is real social proof.
2. **README first** — before building any feature, write what it will do in the README. Then build it.
3. **Never delete old code** — use Git branches: `git checkout -b feature-quiz`
4. **When stuck, time-box it** — spend max 2 hours on a bug alone. Then ask ChatGPT / Claude / Stack Overflow.
5. **Ship ugly, fix later** — a working ugly feature beats a perfect unfinished one every time.
6. **Tag your versions** — when each phase is done, create a GitHub Release: `v1.0`, `v2.0` etc.

---

*You're not just building a project. You're building proof that you can build real software. 🚀*