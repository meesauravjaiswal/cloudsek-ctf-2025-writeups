# Round 2 – Boot Sequence (Chained Exploitation)

This challenge simulated a real-world attack chain leading to full system compromise.

---

## Exploitation Flow

- Client-side reconnaissance  
- JWT authentication analysis  
- Secret key cracking  
- Privilege escalation  
- Checksum bypass  
- Server-Side Template Injection (SSTI)  
- Remote Code Execution  

---

## Key Vulnerabilities

- Weak JWT secret (HS256)  
- Client-side role enforcement  
- Missing server-side authorization  
- Insecure checksum validation  
- Unsafe template rendering (Jinja2)  

---

## Impact

- Full administrative access  
- Remote code execution  
- Complete system compromise  

---

## Reference

Detailed write-up available in the attached PDF.