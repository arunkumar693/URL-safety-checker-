# 🛡️ URL Safety Checker

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> A lightweight, client-side web application designed to inspect and analyze URLs for protocol security, formatting integrity, and high-risk phishing indicators.

---

## 📌 Overview

**URL Safety Checker** is a cybersecurity utility built as part of an internship technical assessment. It acts as a first line of defense by analyzing web links before a user interacts with them. By leveraging native browser APIs and heuristic pattern matching, the tool instantly evaluates whether a URL is safe to browse or displays suspicious characteristics commonly associated with phishing attacks and fraudulent domains.

---

## ✨ Key Features

- **🔍 Syntax & Format Validation:** Uses the robust native JavaScript `URL` interface to verify domain structure, valid TLDs, and proper URL syntax.
- **🔒 Protocol Security Analysis:** Detects whether the target link utilizes encrypted **HTTPS** or leaves traffic vulnerable over unencrypted **HTTP**.
- **🚩 Heuristic Phishing Detection:** Cross-references the URL path, query parameters, and subdomains against a curated database of high-risk keywords (e.g., `login`, `verify`, `wallet`, `banking`, `secure`).
- **📊 Granular Threat Reporting:** Instead of a simple binary result, it provides a detailed breakdown of exact failure points so users understand *why* a link was flagged.
- **🎨 Premium Dark UI/UX:** Designed with a modern, minimalist dark theme featuring smooth animations, responsive grids, and instant visual feedback.

---

## 🛠️ Technology Stack

| Technology | Description |
| :--- | :--- |
| **HTML5** | Semantic markup and structured application layout. |
| **CSS3** | Custom styling, CSS Grid/Flexbox, CSS variables, and keyframe animations. |
| **Vanilla JavaScript (ES6+)** | DOM manipulation, event handling, and core URL parsing logic without external dependencies. |

---

## 📂 Project Structure

```text
URL-Safety-Checker/
│
├── index.html       # Main user interface and application layout
├── style.css        # Styling, responsive design, and theme variables
├── script.js        # Core validation logic, keyword checking, and DOM updates
└── README.md        # Project documentation and setup guide
