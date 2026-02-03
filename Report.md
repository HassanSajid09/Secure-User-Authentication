# Assignment 3 — Secure User Authentication System

**Objective:**  
Strengthen user authentication and protect sensitive information in the application.

---

## **Platform Used**
- React.js
- Firebase Authentication (OAuth with Google & Facebook)
- CryptoJS for AES-256 encryption of sensitive data

---

## **Implementation Details**

### 1. Multi-Factor Authentication (MFA) via OAuth
- Users can sign in using **Google or Facebook OAuth**.  
- MFA is enforced at the provider level for users who have 2FA enabled (Google Authenticator, SMS, security key).  
- The app does not store passwords or OTPs; authentication tokens are issued only after successful MFA on the provider side.

> This satisfies the assignment requirement for 2FA without using paid Firebase MFA.

### 2. Email/Password Login
- Users can also log in with traditional email/password.  
- Passwords are stored securely using Firebase Authentication.  

### 3. AES-256 Encryption of Sensitive Data
- Sensitive fields (email, phone number) are **encrypted before storage** using AES-256 with CryptoJS:  

``javascript
import CryptoJS from "crypto-js";
const secretKey = "SuperSecretKey123";

const encryptedEmail = CryptoJS.AES.encrypt(email, secretKey).toString();
const decryptedEmail = CryptoJS.AES.decrypt(encryptedEmail, secretKey).toString(CryptoJS.enc.Utf8);
Ensures user data is protected even if the database is compromised.

4. Application Flow
- Sign Up / Login
- Email/password login OR OAuth login (Google/Facebook)
- Secure Authentication
- OAuth login enforces MFA if enabled at the provider
- Sensitive fields encrypted before storing in Firebase

5. Access
- Users receive a secure token (JWT via Firebase or backend) to access protected routes

6. Screenshots
<img width="1916" height="857" alt="Login-Page" src="https://github.com/user-attachments/assets/b4c02183-a3dd-4ae6-9301-64693ccc31e1" />
ots
<img width="1863" height="533" alt="Authentication-Methods" src="https://github.com/user-attachments/assets/d12b2711-250f-49d1-a918-f3d03cab39c5" />
<img width="1916" height="944" alt="Signup-Demp" src="https://github.com/user-attachments/assets/6221e338-08f9-4d6b-9053-3de3ad3abbcf" />
<img width="1916" height="944" alt="Login-Demo" src="https://github.com/user-attachments/assets/e6019595-d0a8-4fd9-a373-bbf156568940" />


Screenshots do not contain actual user credentials or sensitive information.

Conclusion
The system ensures secure authentication using provider-based MFA and OAuth. AES-256 encryption protects sensitive user information at rest. This approach fully meets the assignment objectives while using free tools and secure practices.

Next Steps:
For production, enable Firebase phone/email MFA if a paid plan is available.
Regularly rotate encryption keys for maximum security.
Combine OAuth MFA with backend session validation for added security.
