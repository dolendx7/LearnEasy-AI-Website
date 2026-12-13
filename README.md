# LearnEasy AI — Smart Study Assistant

A clean, responsive static web application for **LearnEasy AI**, an AI-powered study companion integrated with an **IBM watsonx Orchestrate** conversational agent.

---

## Overview

LearnEasy AI helps students and learners break down complex academic concepts, understand programming through practical examples, and prepare for exams with revision notes and practice questions—all through an embedded AI chat assistant available in the bottom-right corner of the page.

## Features

- **Simple Explanations** — Converts complex academic topics into clear, easy-to-understand explanations.
- **Programming Assistance** — Helps learners grasp coding concepts with simple code examples and walkthroughs.
- **Exam Preparation** — Supports quick revision with key points and practice MCQs.
- **IBM watsonx Orchestrate Integration** — Embeds a live AI assistant widget (`wxoLoader.js`) configured via `window.wxOConfiguration`.
- **Responsive Design** — Adapts cleanly across desktop and mobile viewports with zero external build dependencies.

## Tech Stack

- **Frontend:** HTML5, CSS3 (Flexbox & CSS Grid), Vanilla JavaScript
- **AI Agent Platform:** IBM watsonx Orchestrate (IBM Cloud, `au-syd` region)

## Project Structure

```text
LearnEasy-AI-Website/
├── index.html      # Main landing page and watsonx Orchestrate chat embed
├── README.md       # Project documentation
├── LICENSE         # MIT License
└── .gitignore      # Git ignore rules
```

## Getting Started

Because this is a static site with no build step required, you can run it directly in any modern browser.

### Option 1: Open Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/dolendx7/LearnEasy-AI-Website.git
   cd LearnEasy-AI-Website
   ```
2. Open `index.html` in your web browser.

### Option 2: Serve Over HTTP (Recommended)
Serving over `localhost` ensures browser security policies for embedded scripts behave consistently:

```bash
# Using Python 3
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## Deploying with GitHub Pages

1. Open the repository on GitHub: `https://github.com/dolendx7/LearnEasy-AI-Website`
2. Go to **Settings** → **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder, then click **Save**.
5. Your site will be published at `https://dolendx7.github.io/LearnEasy-AI-Website/`.

## Configuration Notes

The watsonx Orchestrate chat widget is initialized in `index.html` via `window.wxOConfiguration` (`orchestrationID`, `hostURL`, `rootElementID`, `deploymentPlatform`, `crn`, and `chatOptions.agentId`) and loads `${hostURL}/wxochat/wxoLoader.js?embed=true`.

If you fork or reuse this project for your own watsonx Orchestrate instance, update those values in `index.html` with your own agent's embed configuration.

## License

This project is licensed under the [MIT License](LICENSE).
