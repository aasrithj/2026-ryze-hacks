# 2026-ryze-hacks

This is the project repository for the 2026 Ryze Hacks Hackathon, involving the team members Aasrith Jangala (myself) and Koundinya Namuduri.

# overview

CalmWeb AI is an accessibility-focused browser extension designed to transform visually overwhelming websites into calmer, more readable, distraction-free learning environments. Built with the goal of supporting neurodivergent learners, CalmWeb AI combines artificial intelligence, natural language processing, and webpage analysis to make digital learning more accessible.

# Tools, APIs, and AI models

- **Platform and language:** Chrome Manifest V3, JavaScript, HTML, and CSS.
- **Browser APIs:** Chrome storage (`chrome.storage.sync`, `chrome.storage.local`, and `chrome.storage.session`), tabs, runtime messaging, extension actions, and declarative network request rules. The extension also uses the Web APIs `fetch`, `FontFace`, `Intl.Segmenter`, and `navigator.clipboard`.
- **Ad blocking:** Chrome Declarative Net Request with the project's `rules/ad_rules.json` ruleset.
- **Pop-up detection model:** An on-device text classifier exported as `models/popup_model.json`. It was trained with Python using TF-IDF, truncated SVD dimensionality reduction, and logistic regression. The exported 200-dimensional model processes 3,000 word and word-pair features and reports 98.02% test accuracy and 0.8805 test F1 across 9,574 training examples.
- **Training data:** SMS Spam Collection (UCI / Kaggle / Hugging Face) and the BBC News dataset from Greene & Cunningham (2006).
- **Summarization:** A local extractive summarizer that identifies the article body, splits text into sentences, scores sentences by word importance and position, removes overlap, and produces brief, balanced, or detailed summaries. It does not send page text to an external service.
- **Fonts and supporting data:** OpenDyslexic and the bundled `popup_model.json` model file. The OpenDyslexic font files are included locally in `fonts/`.
- **External AI/API services:** None. CalmWeb AI runs its pop-up model and summarization logic entirely in the browser and does not require an external AI API key or cloud API.

# installation (no Python needed)

Download the packages by navigating to this GitHub repository and clicking the "<> Code" dropdown menu, click "Download ZIP," extract the ZIP via File Explorer (right-click > Extract All), open chrome://extensions, and turn on "Developer mode." Then, click "Load unpacked" and double-click the extracted "2026-ryze-hacks" folder (ensure it contains the manifest.json file). Refresh any tabs that are open in order to see CalmWeb AI function in real time by selecting the puzzle piece icon in your browser and enabling CalmWeb AI. ***Please note that CalmWeb AI fails to function on certain websites due to underlying system errors and a slightly inaccurate AI backend, which will be fixed soon.***

# license

All rights reserved. This project and its code are the exclusive property of Aasrith Jangala and Koundinya Namuduri. No permissions are granted for copying, modifying, or redistributing this work.
