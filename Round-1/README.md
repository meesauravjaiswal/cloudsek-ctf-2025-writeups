# Round 1 – Web & Logic Exploitation

This round focused on identifying and exploiting fundamental vulnerabilities across different scenarios.

---

## Challenges Covered

### Nitro
- Automated transformation of server-provided strings
- Reverse → Base64 encode → formatted submission
- Required scripting due to time constraints

---

### Bad Feedback
- Identified XML parsing behavior
- Exploited XXE to read server files
- Extracted sensitive data from system

---

### Triangle
- Multi-step authentication bypass
- OTP validation missing on server-side
- Used boolean values to bypass checks

---

### Ticket
- Extracted hardcoded credentials from Android app
- Decoded JWT secret
- Forged admin token for privilege escalation

---

## Key Learnings

- Never trust client-side validation  
- Sensitive data should never be hardcoded  
- XML parsing must be secured to prevent XXE  
- Automation is critical for time-based challenges  