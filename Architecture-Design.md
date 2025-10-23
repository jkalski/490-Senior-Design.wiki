# Architecture Overview

SkillSwap is a single-page web app (SPA) built using **Flutter Web (Dart)** with **Firebase** backend services.

---
<img width="681" height="674" alt="image" src="https://github.com/user-attachments/assets/7153ef81-b158-4cb2-ae35-21b103cbe929" />



## System Components

### Client (Frontend)
- Flutter Web (Dart)  
- Handles login, browsing skills, chat, leaving feedback  

### API Layer (Backend)
- Firebase Cloud Functions  
- Processes requests, validates logins, communicates with DB  

### Application Services
- **AuthService** – login/signup  
- **SkillService** – manage skills  
- **MatchService** – find skill matches  
- **NotificationService** – push notifications & updates  

### Data Layer
- Firebase Firestore for users, skills, chats  
- Firebase Storage for images/profile pictures  

### External APIs / Tools
- OpenAI / Pinecone → smarter matching/search  
- SendGrid → email/notifications  
- Google Places API → local swap searches  

### Build & Deployment
- Firebase Hosting  
- GitHub Actions for CI/CD  

---

## Languages / Frameworks / Libraries / Services
- **Frontend:** Dart (Flutter Web)  
- **Backend:** Firebase Cloud Functions (Node.js)  
- **Database:** Firebase Firestore + Firebase Storage  
- **Auth:** Firebase Authentication  
- **Notifications:** Firebase Cloud Messaging + SendGrid  
- **AI/Matching:** OpenAI API + Pinecone  
- **Hosting/CD:** Firebase Hosting + GitHub Actions  

---

## Task Assignments
- **Talin Keshesh** – Backend Functions + Auth/Rules  
- **Sako Asatryan** – Data Models + Chat System  
- **Zakir Rizvi** – CI/CD + Testing  
- **BachViet Nguyen** – Search/AI + Location Services  
- **Justin Kalski** – Lead Frontend + Integrations  
