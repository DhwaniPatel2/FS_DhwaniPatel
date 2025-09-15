

---

## 📌 Project Overview  
**CommUte** is a **full-stack carpooling application** designed for university students.  
It helps reduce **commute costs, traffic congestion, and carbon footprint** by intelligently matching students traveling on similar routes.  

Core principles: **🔒 Safety | 🕶 Anonymity | ⚡ Flexibility | 🌱 Sustainability**  

---

## ⚙️ How It Works  

### 🎨 Frontend (Student-Facing Interface)  
- Students enter **home & campus locations** on a map.  
- Displays **anonymous ride matches** as icons for privacy.  
- Features:  
  - 💬 **In-app chat** for coordination.  
  - 🚻 **Gender & mode preferences** (car, bike, auto, female-only rides).  
  - ⏰ **Scheduling option** for better time optimization.  

### 🔧 Backend (System Operations)  
- **Route Matching Algorithm** finds optimal carpool matches.  
- Security measures:  
  - 🆔 Auto-generated usernames.  
  - 🔐 End-to-end encrypted chat.  
- 🚖 If no student match → fallback rides via **Uber, Ola, Rapido APIs**.  

---

## 🌟 Unique Features  

✔️ **Anonymous Identity** → Unique usernames + avatars, no real names.  
✔️ **Gender & Mode Preference** → Custom ride preferences.  
✔️ **SOS & Live Tracking** → Real-time tracking + emergency alerts.  
✔️ **Reward Points System** → Earn 🎁 points → redeem for 🍔 food, 📚 books, 🎟 student coupons.  

---

## 🖼 System Diagrams  

### 🛠 Technical Architecture  

- 👤 **Authentication Service (JWT/Auth0)**  
- 🚗 **Ride Matching Engine (Geo APIs)**  
- 💬 **Chat Service (Socket.IO)**  
- 🗄 **MongoDB + Redis**  
- 🚖 **External APIs: Uber, Ola, Rapido, CampusRide**  

<img width="2048" height="2048" alt="Gemini_Generated_Image_r4oyhwr4oyhwr4oy" src="https://github.com/user-attachments/assets/5c15bf19-4b3b-472d-9726-6fa5f1ad36c6" /># 🚗 CommUte – Student Commute Optimizer
---

### 👥 Non-Technical Workflow  

Steps:  
1. 🔑 Login & verify ID.  
2. 📝 Enter location, destination, preferences.  
3. 🔎 Get ride matches.  
4. 💬 Secure chat & confirm ride.  
5. 📍 Live ride tracking + SOS.  
6. 🎁 Earn rewards & coupons post-ride.  
<img width="2048" height="2048" alt="Gemini_Generated_Image_r4oyhwr4oyhwr4oy (1)" src="https://github.com/user-attachments/assets/17513895-09bd-4df8-aa74-b00fbf3fbd1d" />


---

## 💻 Tech Stack  

| Layer            | Technology Used |
|------------------|-----------------|
| **Frontend**     | React Native, Google Maps API |
| **Backend**      | Node.js, Express.js |
| **Database**     | MongoDB (main), Redis (cache) |
| **Auth & Security** | JWT, Auth0, Socket.IO (E2E encrypted chat) |
| **External APIs** | Uber, Ola, Rapido, CampusRide |

---
```
##Pseudo-code

FUNCTION main():
    userLogin()
    enterPreferences()
    rideMatch()

FUNCTION userLogin():
    authenticate student
    generate anonymous username

FUNCTION enterPreferences():
    input home, campus, gender, mode, schedule

FUNCTION rideMatch():
    search for matching students
    IF match found:
        startChat()
        liveTracking()
        rewardSystem()
    ELSE:
        suggestExternalOptions()

FUNCTION startChat():
    secure encrypted chat between matched students

FUNCTION liveTracking():
    enable GPS + SOS
    on ride completion → rewardSystem()

FUNCTION rewardSystem():
    add reward points
    IF threshold reached:
        issue discount coupon

FUNCTION suggestExternalOptions():
    fetch rides from Uber, Ola, Rapido
    display options to user

```

## 🎯 Why CommUte?  

CommUte isn’t just a ride-sharing app – it’s a **student-focused ecosystem**:  
- 🌱 **Sustainable & eco-friendly**  
- 🔒 **Safe & anonymous**  
- 🎁 **Reward-driven**  
- 🚀 **Scalable with real-world integrations**  

---

## 📂 Repository Structure  

