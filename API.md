# REST API & Controllers

---

## Controllers

- **AuthService**
  - `register()`, `login()`, `logout()`, `resetPassword()`
- **UserService**
  - `getProfile()`, `updateProfile()`, `uploadAvatar()`
- **SkillService**
  - `listSkills()`, `createListing()`, `updateListing()`
- **MatchService**
  - `getRecommendations()`, `acceptMatch()`, `rejectMatch()`
- **ChatService**
  - `startThread()`, `sendMessage()`, `streamMessages()`
- **NotificationService**
  - `subscribeWebPush()`, `markRead()`
- **ReviewService**
  - `createReview()`, `getReviews()`

---

## API Endpoints

- `POST /api/auth/register` – create new user  
- `POST /api/profile/update` – update profile info  
- `POST /api/skills/create` – add a skill listing  
- `GET /api/match/recommendations` – fetch skill matches  
- `POST /api/chat/start` – start new chat thread  
- `POST /api/notify/send` – send notification  
