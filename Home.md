Welcome to the Prepwise---AI-Powered-Interview-Preparation-Platform wiki!
# 📚 Welcome to the Prepwise — AI-Powered Interview Preparation Platform Wiki!

Prepwise is your personalized AI-driven solution to mock interviews, built to help you ace job interviews with confidence. This wiki is designed to help you understand the vision, development process, setup instructions, and advanced features of Prepwise in greater detail.

---

## 🚀 Project Overview
Prepwise is more than a project—it's a step towards the future of intelligent learning systems. By combining voice interaction, artificial intelligence, and sleek design, it aims to deliver a smart and immersive interview practice experience. 


![Untitled design](https://github.com/user-attachments/assets/a03d07bd-cbda-4c21-bcb4-ddc0fa3e07d6)

This platform enables:
- Real-time AI-powered mock interviews
- Voice interaction via Vapi AI agents
- Generative responses and evaluation using Google Gemini
- Scoring, feedback, and improvement tracking
- Easy-to-use dashboards and responsive UI

Whether you’re a developer looking to learn full-stack AI integration or a job seeker preparing for technical interviews, Prepwise is built for you.

---

## 📍 Project Roadmap
| Phase | Description |
|-------|-------------|
| ✅ v1.0 | Core MVP: Authentication, create AI interviews, feedback generation, user dashboard |
| 🚧 v1.1 | Transcript sharing, keyword-based feedback, question replay, auto-summary |
| 🔮 v2.0 | Personalized question sets, role/company-specific interviews, gamified learning modules, NLP-based performance scoring |

---

## 📦 Current Status
Prepwise v1.0 is fully functional for local development and testing. Further improvements are planned to enhance AI interactivity and user engagement based on feedback and emerging AI capabilities.

---

## 🧠 How It Works
1. **User Registration & Login:** Authentication handled via Firebase Auth (Email/Password based).
2. **Interview Generation:** The user inputs preferences; Vapi AI generates voice-based interview flow with contextual questions using Gemini prompts.
3. **Conversation Capture:** User replies via microphone input; responses are captured in real-time.
4. **Feedback System:** Post-interview, Gemini processes the transcript and returns detailed feedback.
5. **Dashboard View:** All interviews and results are logged under a secure dashboard.
6. **Transcript Access:** Users can access full transcripts and feedback scores.

---

## 🛠 Tech Stack
- **Frontend:** Next.js, Tailwind CSS, shadcn/ui
- **Authentication & DB:** Firebase Auth, Firebase Firestore
- **AI & Voice:** Vapi AI Voice Agents, Google Gemini API
- **Schema Validation:** Zod
- **Deployment Ready:** Vercel (optional)

---

## 📁 Repository Structure
```
├── app/
│   ├── (root)/              # Pages, layout, and routes
│   ├── api/                 # API handlers for AI and feedback
│   └── interview/[id]/      # Dynamic interview feedback pages
├── lib/
│   ├── actions/             # Logic for AI generation and Firebase calls
│   └── utils.ts             # Reusable utility functions
├── public/                  # Static assets and images
├── styles/                 
│   └── globals.css          # Tailwind and global styles
├── .env.local               # Environment configuration
├── README.md                # Project readme
└── package.json             # Dependencies
```

---

## ⚙️ Environment Setup
To configure Prepwise locally, you’ll need API keys and tokens. Here's a breakdown:

1. **Vapi AI Credentials**
   - `NEXT_PUBLIC_VAPI_WEB_TOKEN`
   - `NEXT_PUBLIC_VAPI_WORKFLOW_ID`

2. **Google Gemini Key**
   - `GOOGLE_GENERATIVE_AI_API_KEY`

3. **Firebase Configuration**
   - `NEXT_PUBLIC_FIREBASE_API_KEY`
   - `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
   - `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
   - `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`
   - `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
   - `NEXT_PUBLIC_FIREBASE_APP_ID`
   - `FIREBASE_PROJECT_ID`
   - `FIREBASE_CLIENT_EMAIL`
   - `FIREBASE_PRIVATE_KEY`

---

## 👥 Target Users
- **Job Seekers:** Practice real interviews and receive AI-driven feedback
- **Developers:** Learn about integrating AI into real-world apps
- **Educators/Institutes:** Adapt the system for mock interview training and assessments

---

## 🤝 Community & Support
For questions, issues, or enhancements:
- 💬 [JavaScript Mastery Discord](https://discord.gg/JavaScriptMastery)
- 📫 [LinkedIn – Sanskriti Sourya](https://www.linkedin.com/in/sanskriti-sourya)
- 🌐 GitHub Issues for bug reports & feature requests

---

## ✨ Contribution Guide
We love open source contributions. To contribute:
1. Fork the repository
2. Create a new branch: `git checkout -b feature-name`
3. Make your changes and commit: `git commit -m "Add new feature"`
4. Push your branch: `git push origin feature-name`
5. Open a Pull Request on GitHub

---

## 📜 License
This project is licensed under the MIT License — feel free to use, modify, and share it.

---

Thanks for checking out **Prepwise**! We’re building something that makes interview preparation smarter and more accessible. 🌟
