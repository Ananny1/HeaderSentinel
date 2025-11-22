# 📌 HeaderSentinel  
### Lightweight Security Header Scanner for HTTP/HTTPS Websites  

HeaderSentinel is a simple Python-based tool that passively analyzes HTTP response headers and identifies missing, weak, or misconfigured security headers.  
It is ideal for learning web security, lab testing, or quick assessments.

---

## 🔍 Features

HeaderSentinel checks for the following headers:

- **Content-Security-Policy (CSP)**
- **Strict-Transport-Security (HSTS)**
- **X-Frame-Options**
- **X-Content-Type-Options**
- **Referrer-Policy**
- **Permissions-Policy / Feature-Policy**
- **X-XSS-Protection** (legacy)
- **Server / X-Powered-By** info leakage
- **Set-Cookie security flags:**
  - Secure  
  - HttpOnly  
  - SameSite  

The tool outputs:

- ✔ Human-readable results in the terminal  
- ✔ Optional JSON report  

---

## ▶️ Usage

### **Basic scan**
```bash
python3 headersentinel.py https://example.com
Export results to JSON
bash
Copy code
python3 headersentinel.py https://example.com --json output.json
Custom timeout
bash
Copy code
python3 headersentinel.py https://example.com --timeout 5
📦 Installation
1. Install dependencies
bash
Copy code
pip3 install requests
2. Clone the repository
bash
Copy code
git clone https://github.com/yourname/HeaderSentinel.git
cd HeaderSentinel
3. Run the script
bash
Copy code
python3 headersentinel.py https://example.com
📁 Project Structure
bash
Copy code
HeaderSentinel/
│
├── headersentinel.py     # Main scanner script
├── README.md             # Project documentation
└── LICENSE               # Optional (MIT recommended)
📌 How It Works
HeaderSentinel performs a single GET request to a target URL and analyzes the returned headers.
It then classifies each header as:

OK → present and correctly configured

WEAK → present but not ideal

MISSING → header not found

EXPOSED → server leaks software/version

WARN → cookie flags incomplete

INFO → informational header

No exploitation or intrusive activity is performed — purely passive.

🔒 Why Security Headers Matter
Security headers help:

Prevent clickjacking

Reduce XSS risks

Enforce HTTPS usage

Block MIME-type sniffing

Restrict browser features

Protect cookies

HeaderSentinel helps you identify weak spots quickly.

👤 Author
Sayed Hasan Isa
Developer • Cybersecurity Student

📝 License
This project is open-source under the MIT License.