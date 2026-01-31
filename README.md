# Playwright Tamil Transliteration Tests

This repository contains automated end-to-end tests written using **Playwright** to validate the Tamil transliteration functionality available at:

👉 https://tamil.changathi.com/

The tests focus on verifying how Thanglish (Tamil written in English letters) is handled across positive, negative, and UI scenarios.

---

## 🧪 Test Coverage

### ✅ Positive Functional Tests (Pos_Fun)
- Simple daily sentences
- Compound and complex sentences
- Past, present, and future tense
- Polite and informal requests
- Singular and plural forms
- Mixed Tamil + English content
- Long paragraphs with real-world context

### ❌ Negative Functional Tests (Neg_Fun)
- Joined words without spaces
- Typos and misspellings
- Slang and informal misuse
- Extra spaces and punctuation issues
- Currency, units, and abbreviations
- Overly long inputs with errors

### 🎨 UI Test (Pos_UI)
- Verifies real-time Tamil output update behavior

---

## 🛠️ Tech Stack

- **Playwright**
- **Node.js (LTS)**
- **GitHub Actions** (CI)
- **JavaScript / TypeScript**

---

## 📁 Project Structure

```text
.
├── tests/
│   └── tamil-transliteration.spec.ts
├── playwright.config.ts
├── package.json
├── package-lock.json
├── .github/
│   └── workflows/
│       └── playwright.yml
└── README.md
🚀 Getting Started (Local Setup)
1️⃣ Clone the repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2️⃣ Install dependencies
npm ci
3️⃣ Install Playwright browsers
npx playwright install --with-deps
4️⃣ Run tests
npx playwright test
📊 View Test Report
After running tests locally:
npx playwright show-report
In GitHub Actions, the Playwright HTML report is uploaded as an artifact named:
playwright-report
(Available for 30 days after each workflow run)
⚙️ GitHub Actions CI
Tests automatically run on:
push to main or master
pull_request to main or master
Workflow file:
.github/workflows/playwright.yml
⚠️ Notes & Limitations
The site under test is a third-party public website
Output assertions are currently limited to visibility checks
Text accuracy validation can be extended when stable output selectors are available
📌 Future Improvements
Add explicit Tamil output validation
Add screenshots on failure
Improve selector strategy for output area
Parameterize test data
👩‍💻 Author
Nilusha Madhuwanthi
Playwright Automation Tests for Academic / QA Validation Purposes
📄 License
This project is intended for educational and testing purposes only.

---

If you want, I can also:
- 🔧 **Fix the test logic** (input & output using same locator is a bug)
- 🧪 Convert these into **data-driven tests**
- 📊 Add **expected Tamil outputs**
- 🏷️ Add badges (Playwright, GitHub Actions status)

Just tell me 💬


ChatGPT can make mistakes. Check important info.
