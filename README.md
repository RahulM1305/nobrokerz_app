#  GatePass – Visitor Approval System

GatePass is a Flutter-based mobile application designed for gated communities to manage visitor entry securely and efficiently.  
It provides **role-based access** for **Residents** and **Security Guards**, enabling real-time visitor approvals using Firebase.

---

##  Features

###  Resident
- Pre-approve visitors in advance
- Approve or deny visitor requests in real time
- View visitor history (Log Book)
- Secure login with role validation

###  Security (Guard)
- Request visitor approval by house number
- Receive instant updates when residents take action
- View complete visitor request history
- Simple and intuitive guard dashboard

---

##  Tech Stack

- **Flutter** – Cross-platform mobile development  
- **Firebase Authentication** – Secure login & role-based access  
- **Cloud Firestore** – Real-time database for visitor requests  
- **StreamBuilder** – Live UI updates without refresh  
- **Material UI** – Clean and responsive design  

---

##  Project Structure (Simplified)

```text
lib/
├── auth/
│   ├── resident_login_screen.dart
│   ├── security_login_screen.dart
│   └── resident_signup_screen.dart
├── resident/
│   ├── resident_home.dart
│   ├── pre_approval_tab.dart
│   └── approval_requests_tab.dart
├── guard/
│   ├── guard_home.dart
│   ├── request_approval_screen.dart
│   └── visitor_request_log_screen.dart
├── directory/
│   └── log_book_tab.dart
├── splash_screen.dart
└── main.dart
```

### Learnings from this Project
-Implemented role-based authentication in Flutter
-Worked with real-time Firestore streams
-Managed app state using setState and StreamBuilder
-Designed scalable and reusable UI components
-Understood real-world client–server interaction using Firebase

### Future Improvements
-Push notifications using Firebase Cloud Messaging (FCM)
-OTP-based authentication
-Admin dashboard for society management
-QR-based visitor entry
-Analytics and reporting for visitor data

### Author
-Rahul Mishra
-LinkedIn: https://www.linkedin.com/in/rahulm1305
-GitHub: https://github.com/RahulM1305
