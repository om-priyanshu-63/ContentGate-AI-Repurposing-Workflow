# 🚀 ContentGate AI – Intelligent Real Estate Content Automation

**ContentGate AI** is a Python-based, AI-powered content generation and repurposing workflow developed for real estate marketing operations.

Built for **Investors Propmart**, the system streamlines the process of collecting real estate news, identifying relevant topics, avoiding repetitive content, generating multi-platform marketing drafts, and checking content against brand and regulatory guidelines.

Powered by **Python and Google Gemini AI**, ContentGate AI transforms real estate updates into structured, ready-for-review content for Instagram, LinkedIn, YouTube, and AI-powered search platforms.

> **Human-in-the-Loop Approach:** ContentGate AI generates and reviews content drafts but never publishes automatically. Every output remains subject to human verification and approval.

---

## ✨ Key Features

### 1. Automated News & Regulatory Ingestion
- Collects real estate and regulatory updates through configurable RSS feeds.
- Supports Gurugram real estate market information.
- Includes an offline demo mode with sample real estate stories.
- Organizes news based on categories and sources.

### 2. Intelligent Topic Deduplication
- Implements a rolling 30-day topic deduplication system.
- Identifies previously covered topics using keyword overlap.
- Prevents repetitive content ideas.
- Prioritizes relevant topics using micro-market keywords.

### 3. AI-Powered Content Generation
Uses Google Gemini AI to transform relevant news into multiple content formats:

- **Long-Form Video Scripts:** Structured 5–8 minute video outlines.
- **Instagram & LinkedIn Posts:** Platform-oriented social media content.
- **Hinglish Reels:** Short-form video scripts with hooks and visual suggestions.
- **Instagram Stories:** Polls and question-box ideas.
- **GEO Content:** Generative Engine Optimization Q&A blocks for AI search visibility.

### 4. Automated Compliance Audit
Includes a pre-publication content checking mechanism covering:

- Prohibited investment and price appreciation promises.
- Haryana RERA registration reminders for named projects and builders.
- AI-generated video disclosure reminders.
- Standard WhatsApp CTA verification.
- Mandatory editorial, legal, and brand approval reminders.

### 5. Human Approval Workflow
- Generates structured Markdown reports.
- Includes source references and topic relevance scores.
- Displays skipped duplicate topics.
- Provides automated compliance findings.
- Keeps final publishing decisions under human control.

---

## 🏗️ System Architecture

The project follows a modular five-stage pipeline.

| Stage | Module | Function |
|---|---|---|
| Stage 1 | `ingest.py` | Collects news and regulatory updates |
| Stage 2 | `deduplicate.py` | Filters duplicate topics and calculates relevance scores |
| Stage 3 | `generator.py` | Generates multi-format content using Gemini AI |
| Stage 4 | `compliance.py` | Checks content against brand and regulatory rules |
| Stage 5 | `main.py` | Combines everything into a review-ready report |

### Workflow

```text
        Real Estate News & RSS Feeds
                    |
                    ▼
          1. News Ingestion
                    |
                    ▼
        2. Topic Deduplication
           & Relevance Scoring
                    |
                    ▼
          3. AI Content Generation
              (Google Gemini)
                    |
                    ▼
          4. Compliance Audit
                    |
                    ▼
          5. Markdown Report
                    |
                    ▼
          Human Review & Approval
                    |
                    ▼
             Ready to Publish
```

---

## 📂 Project Structure

```text
contentgate-ai/
│
├── config/
│   ├── sources.json
│   └── compliance_rules.json
│
├── data/
│   └── published_topics.json
│
├── src/
│   ├── __init__.py
│   ├── ingest.py
│   ├── deduplicate.py
│   ├── generator.py
│   ├── compliance.py
│   └── main.py
│
├── output/
│   └── .gitkeep
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Google Gemini AI | AI-powered content generation |
| Google Gen AI SDK | Gemini API integration |
| Feedparser | RSS news ingestion |
| JSON | Configuration and topic management |
| Python Dotenv | Environment variable management |
| Markdown | Structured content reports |

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.9 or above
- Git
- Google Gemini API Key (required for live AI generation)

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd contentgate-ai
```

### Step 2: Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Gemini API

Create a `.env` file in the project root directory.

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Get your API key from Google AI Studio:

https://aistudio.google.com/apikey

**Important:** Never upload your `.env` file or API key to GitHub.

---

## ▶️ How to Run

### 1. Offline Demo Mode

Run the complete pipeline without requiring an API key.

```bash
python src/main.py --demo
```

This mode uses sample Gurugram real estate stories and local content templates.

### 2. Live AI Mode

Run the pipeline using configured RSS feeds and Google Gemini AI.

```bash
python src/main.py --live
```

The system will:

1. Fetch available RSS news.
2. Identify fresh and relevant topics.
3. Filter previously covered topics.
4. Generate AI-powered content drafts.
5. Run the compliance audit.
6. Save the final report.

### 3. View Generated Output

Generated Markdown reports are automatically saved inside:

```text
output/
```

Example:

```text
output/
└── post_drafts_2026-12-30.md
```

The report contains content drafts, source references, skipped topics, and compliance findings.

---

## ⚙️ Configuration

### News Sources

Edit:

```text
config/sources.json
```

Add RSS feeds to customize news collection.

Example:

```json
{
  "rss_feeds": [
    {
      "name": "Real Estate News",
      "url": "YOUR_RSS_FEED_URL",
      "category": "news"
    }
  ],
  "priority_keywords": [
    "gurugram",
    "dwarka expressway",
    "new gurugram",
    "rera",
    "metro",
    "rental"
  ]
}
```

### Compliance Rules

Edit:

```text
config/compliance_rules.json
```

You can customize:

- Brand name.
- WhatsApp contact CTA.
- RERA and DTCP portal references.
- Restricted marketing phrases.
- Builder and project mention triggers.
- Mandatory approval and verification checks.
- Real-photo posting schedule.

### Published Topic Memory

Edit:

```text
data/published_topics.json
```

Add previously published topics with their dates and keywords to help the system identify repetitive content within the configured 30-day lookback period.

---

## 🎯 Project Objectives

ContentGate AI aims to solve common challenges in real estate content marketing:

- Reduce manual research and content preparation time.
- Maintain consistency across social media platforms.
- Avoid repetitive news-based content.
- Improve content relevance through keyword prioritization.
- Encourage responsible and compliant real estate communication.
- Simplify multi-platform content repurposing.
- Support AI-search-friendly content creation.

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- Automated social media scheduling and publishing.
- Advanced semantic similarity using NLP embeddings.
- Real-time real estate news monitoring.
- Integration with LinkedIn, Instagram, and YouTube APIs.
- Performance analytics and engagement tracking.
- Web-based content management dashboard.
- Advanced source verification and fact-checking.
- Historical content analytics and topic trend detection.

---

## ⚠️ Disclaimer

ContentGate AI is a content research and drafting assistant. Its automated compliance checks are preliminary checks and do not guarantee legal or regulatory compliance.

All generated content, statistics, project details, and regulatory information must be independently verified before publication.

The system does not provide legal, tax, or investment advice and does not automatically publish content.

---

## 👨‍💻 Author

**Om Priyanshu Lal**

MCA Graduate | Python | AI & Automation | Content Strategy

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

⭐ If you find this project interesting, consider giving it a star!
