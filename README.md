# RENDER Studio ✨

![RENDER Studio Dashboard](./screenshot.png)

RENDER Studio is a cutting-edge web application that empowers brands to magically transform their brand URL into stunning, schedule-ready Instagram Carousel posts. Leveraging AI, RENDER Studio automatically extracts your brand's unique identity (colors, typography, vibe) and engineers perfectly styled, on-brand content in seconds.

## 🌟 Features
- **Brand Identity Extraction:** Input a URL and instantly get your brand's core colors, typography, and content style.
- **AI-Powered Ideation:** Enter a direction or prompt, and generate creative, engaging post concepts automatically using Google's Gemini models.
- **Dynamic Image Generation:** Utilizes OpenAI's latest image models (with high-fidelity SVG fallbacks) to render editorial-quality carousel graphics matched exactly to your brand's aesthetic.
- **Automated Scheduling:** Review your finalized post and schedule it directly to Instagram through the Blotato API integration.
- **Secure Access:** Built-in basic authentication ensuring that only authorized users can access the application.

## 🚀 Live Demo
The application is securely deployed on Railway.  
**URL:** [https://render-studio-production-2daf.up.railway.app](https://render-studio-production-2daf.up.railway.app)

*Note: Access is restricted. Please contact the administrator for login credentials.*

## 💻 Tech Stack
- **Frontend:** HTML5, Vanilla JavaScript, CSS3 (Custom Design System with Inter & Playfair Display fonts).
- **Backend:** Python (Standard Library `http.server`).
- **AI/APIs:** Gemini (Ideation), OpenAI (Imagery), Blotato (Scheduling).

## 🛠️ Local Development Setup

To run this application locally, you'll need Python installed on your machine.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Lakshya330-sudo/RENDER-studio.git
   cd RENDER-studio
   ```

2. **Configure Environment Variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   LOGIN_USERNAME=your_username
   LOGIN_PASSWORD=your_password
   GEMINI_API_KEY=your_gemini_key
   OPENAI_API_KEY=your_openai_key
   BLOTATO_API_KEY=your_blotato_key
   ```
   *Note: If `LOGIN_USERNAME` and `LOGIN_PASSWORD` are not set, local authentication is bypassed.*

3. **Start the server:**
   ```bash
   python server.py
   ```
   The application will be available at `http://localhost:8081`.

## 🚢 Deployment (Railway)
This project is configured out-of-the-box for seamless deployment on Railway.

1. Install the Railway CLI: `npm install -g @railway/cli`
2. Initialize your project: `railway init`
3. Configure your environment variables in the Railway Dashboard.
4. Deploy: `railway up`

---

*Designed and developed to automate high-retention short-form carousel content.*
