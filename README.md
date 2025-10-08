# Stored XSS Attack Walkthrough 🚨


This project demonstrates a Stored Cross-Site Scripting (XSS) attack using DVWA. Stored XSS occurs when malicious scripts are permanently stored on a target server (e.g., in a database or comment field) and executed whenever a user views the infected page.

Through this walkthrough, we explore payload execution across Low, Medium, and High security levels in DVWA.

## 🚀 Steps & Screenshots

### 1. Open DVWA 

### 2. Click upon the Stored XSS

![Set Security Low](screenshots/Stored%20xss.png)

### 3. Setting the Security level to Low

![Set Security Low](screenshots/Security%20Low.png)

### 4. Enter the name and Message (you can try anything)

![Set Security Low](screenshots/Enter%20name%20and%20msg.png)

### 5. The values are stored 

![Set Security Low](screenshots/name%20and%20msg%20is%20stored.png)

### 6. Enter the first malicious pop-up message and then see the result
Payload:<script>alert("hello")</script>

![Set Security Low](screenshots/enter%20first%20malicious%20pop%20up%20message%20and%20then%20see%20.png)

### 7. After putting the malicious script refresh the page once you should see  there will be a pop-up appering. It shows that the website is vulnerable to "Stored XSS Attack".

![Set Security Low](screenshots/after%20putting%20the%20malicious%20pop%20up%20command%20then%20refresh%20and%20see.png)

### 8. Now Clear the guest book and then move further

![Set Security Low](screenshots/Clear%20the%20guest%20book%20first.png)

### 9. Now setup the security level to medium 

![Set Security Low](screenshots/set%20security%20to%20medium.png)

### 10. Increase the input lengths of the boxes first for testing the long scripts 

![Set Security Low](screenshots/increase%20the%20maxlength%20.png)

### 11. Trying with the pop-up based script , you should see the sanitization
Payload:<script>alert("hello")</script>

![Set Security Low](screenshots/script%20tag%20cutoff.png)

### 12. Bypassing the script based sanitization with extra "script" tag
Payload:<scr<script>ipt>alert("hello")</script>

![Set Security Low](screenshots/bypassing%20the%20script%20sanitization.png)

### 13. Now Clear the guest book and then move further

![Set Security Low](screenshots/Clear%20the%20guest%20book%20first.png)

### 14. Now setup the security level to high

![Set Security Low](screenshots/security%20to%20high.png)

### 15. Increase the input lengths of the boxes first for testing the long scripts 

![Set Security Low](screenshots/increase%20the%20maxlength%20.png)

### 16. Trying with the nested script tag first in high security
Payload:<scr<script>ipt>alert("hello")</script>

![Set Security Low](screenshots/trying%20with%20nested%20script.png)

### 17. We see the script tag is fail so , lets try with malicious image tag that we have used before (You can test your script by your own way)

![Set Security Low](screenshots/malicious%20image%20tag%20high%20security.png)


### 16. Trying with the nested script tag first in high security
Payload: <img src=x OnMouseOver=alert("hello")>

![Set Security Low](screenshots/look%20at%20the%20result%20and%20hover%20the%20mouse.png)


## 📊 Results

Low Security → Basic <script> injection works immediately.

Medium Security → Partial sanitization in place, bypassed with obfuscation.

High Security → More robust filtering, but alternative tags (img, onmouseover) still execute payloads.

Impact → Cookies, sessions, and user data exposed across all visitors.


## 📝 Key Learnings

Stored XSS persists in the database and impacts all users who visit the infected page.

Security levels in DVWA apply various filters and sanitization methods.

Attackers can bypass filters using techniques like nested scripts, attribute injection, and encoding tricks.

Input validation and proper sanitization are critical defenses.


### 🔒 Mitigation

1.Input Validation & Sanitization → Reject/strip dangerous characters.

2.Output Encoding → Encode untrusted data before rendering.

3.Content Security Policy (CSP) → Block inline scripts & untrusted sources.

4.Secure Cookies → Use HttpOnly + SameSite to prevent theft.

5.WAF Rules → Detect and block malicious payloads.

6.Safe Framework Practices → Avoid innerHTML; use templating auto-escaping.

7.Continuous Testing → Regular pentesting with tools like OWASP ZAP/Burp Suite


## Author
👤 **Aditya Srichandan**  
- 💼 Aspiring SOC Analyst | Cybersecurity Enthusiast  
- 🌐 [LinkedIn](https://www.linkedin.com/in/aditya-srichandan/)  
- 📂 [GitHub](https://github.com/Adi-CUTM)  


## Disclaimer
This project is for **educational and research purposes only**.  
Do not attempt these attacks outside a controlled lab environment.

