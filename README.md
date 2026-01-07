# 🔒 Screenshot Blocker

A **browser-based content protection system** designed to **detect screen capture attempts, restrict user actions, and dynamically obscure protected content** in response to potential data leakage events.

This project demonstrates **client-side screen protection techniques within modern browser security constraints**.

---

## ☝️ NOTE

This program is not open source. This page is to show the details of the program.

## 📌 Overview

The Screenshot Blocker implements **multiple defensive layers** to discourage and disrupt:
- Screenshot attempts
- Snipping tools
- Print actions
- Background tab capture
- Focus loss and window switching

When a restricted action is detected, protected content is **immediately hidden** and replaced with a secure overlay until the user explicitly restores access.

---

## ✨ Key Capabilities

- Detection of common screenshot and snipping shortcuts  
- Automatic content masking on tab or window focus loss  
- Printing restriction via keyboard interception  
- Dynamic watermark overlay using Canvas API  
- Full-screen blur and lock interface  
- Periodic watermark regeneration  
- Context menu suppression  
- Responsive, modern UI using Tailwind CSS  

---

## 🧠 Technical Approach

### 1. Keyboard Event Monitoring
The application monitors restricted key combinations including:
- Print Screen
- Snipping shortcuts (Windows & macOS)
- Print commands

Upon detection, the system:
- Prevents default browser behavior
- Locks the protected view
- Displays a secure overlay

---

### 2. Focus & Visibility Enforcement
Protected content is automatically hidden when:
- The browser tab becomes inactive
- The window loses focus
- Page visibility changes

This prevents background capture and unintended exposure.

---

### 3. Watermark Rendering
A rotating watermark is rendered using a full-screen canvas overlay containing:
- Timestamp
- Randomized session token
- Ownership label

This discourages redistribution and enables traceability.

---

### 4. Visual Obfuscation Layer
A fixed, blurred overlay ensures:
- Captured frames are unusable
- Screen recordings show obscured content
- Manual restoration is required

---

## 🛠️ Technology Stack

- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript
- Canvas API

No backend services or external dependencies are required.

---

## 📂 Project Structure

```bash

/
├── app.js            # JS logic
├── index.html        # UI, styles, and logic
├── OG.png            # Sample protected asset
├── README.md           
└── style.css         # General styles

```
## 📖 Author

This program was authored by **Abubakar Dahir Hassan**