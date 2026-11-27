Simunye Skills SA

A mobile-first practical skills simulation application designed to make vocational and workplace skills learning more accessible to South African learners.

Project Overview

Simunye Skills SA is designed around practical, interactive learning experiences for learners who may have limited internet access or use entry-level smartphones.

The application combines skills simulations, multilingual learning support, data-saving options and learner progress tracking.

Key Features

- Practical Skills Simulations: Interactive scenarios covering different vocational and workplace skills.
- Multilingual Support: Language options representing South Africa's 11 official spoken languages and South African Sign Language.
- Offline-First Learning Design: Local progress storage and learning experiences designed to support limited connectivity.
- Device Capability Detection: Automatically recommends a suitable performance profile.
- Data Saver: Configurable settings for lower-resource devices and data-conscious learning.
- Learner Progress: XP, levels, streaks, badges and completion records.
- Micro-Credentials: Certificate generation following qualifying simulation completion.
- AI Tutor: Optional Gemini-powered hints and career guidance, with fallback responses when AI is unavailable.
- Progress Synchronisation: Backend endpoint designed to receive learner progress updates.

Technology Stack

Technology| Purpose
React| Frontend interface
TypeScript| Application logic and type safety
Vite| Development tooling
Node.js| Server runtime
Express.js| Backend API
Google Gemini API| AI-powered learning hints
Local Storage| Local learner data and preferences
Tailwind CSS| Interface styling

Project Structure

Skillsiim/
├── assets/
├── src/
│   ├── components/
│   │   ├── certificates/
│   │   ├── common/
│   │   ├── datasaver/
│   │   ├── home/
│   │   ├── profile/
│   │   ├── sasl/
│   │   ├── simulations/
│   │   └── skills/
│   ├── i18n/
│   ├── services/
│   ├── simulations/
│   ├── App.tsx
│   ├── types.ts
│   └── main.tsx
├── .env.example
├── index.html
├── package.json
├── server.ts
└── vite.config.ts

Getting Started

Requirements

- Node.js
- npm
- Git

1. Clone the repository

git clone https://github.com/april07-pi/Skillsiim.git

2. Open the project directory

cd Skillsiim

3. Install dependencies

npm install

4. Configure the Gemini API (optional)

Set the "GEMINI_API_KEY" environment variable if you want to use the online AI tutor.

Never commit your private API key to GitHub.

5. Start the development server

npm run dev

Open the local address displayed in your terminal.

Backend API

Method| Endpoint| Purpose
GET| "/api/health"| Check server health
POST| "/api/sync"| Receive learner progress synchronisation data
POST| "/api/ai/hint"| Generate an AI learning hint or fallback response

Learning and Development Concepts

This project demonstrates practical experience with:

- Component-based frontend development.
- TypeScript interfaces and data modelling.
- Responsive mobile-first application design.
- Local data persistence.
- Device capability detection.
- Multilingual application architecture.
- REST API development.
- External AI API integration.
- Offline and online application states.

Current Development Limitations

- The progress synchronisation endpoint currently acknowledges incoming data but does not persist it in a database.
- Gemini-powered hints require an internet connection and a valid API key.
- Offline fallback hints provide limited guidance compared with the online AI tutor.
- Local learner progress is stored on the device rather than in a central user database.
- Language options are implemented in the application, but this does not independently establish that every translation or SASL resource is complete.

Future Improvements

- Add secure user authentication.
- Implement persistent cloud-based learner profiles.
- Build a reliable offline synchronisation queue.
- Expand and validate translated learning content.
- Add automated tests.
- Improve certificate verification.
- Add deployment documentation.

Project Purpose

Simunye Skills SA explores how accessible technology, multilingual interfaces and practical simulations can support skills development in South Africa.

---

Developer: Nokwazi Nobuhle Xaba

GitHub: "april07-pi" (https://github.com/april07-pi)
