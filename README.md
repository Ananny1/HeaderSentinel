📌 HeaderSentinel
Lightweight Security Header Scanner for HTTP/HTTPS Websites

HeaderSentinel is a simple Python-based tool that passively analyzes HTTP response headers and identifies missing, weak, or misconfigured security headers.
It is ideal for learning web security, lab testing, or quick assessments.

🔍 Features

HeaderSentinel checks for the following headers:

Content-Security-Policy (CSP)

Strict-Transport-Security (HSTS)

X-Frame-Options

X-Content-Type-Options

Referrer-Policy

Permissions-Policy / Feature-Policy

X-XSS-Protection (legacy)

Server / X-Powered-By info leakage

Set-Cookie security flags:

Secure

HttpOnly

SameSite

The tool outputs:

Human-readable results in the terminal

Optional JSON report

▶️ Usage
Basic scan
python3 headersentinel.py https://example.com

Export results to JSON
python3 headersentinel.py https://example.com --json output.json

Custom timeout
python3 headersentinel.py https://example.com --timeout 5

📦 Installation
1. Install dependencies
pip3 install requests

2. Clone the repository (after you upload it)
git clone https://github.com/yourname/HeaderSentinel.git
cd HeaderSentinel

3. Run the script
python3 headersentinel.py https://example.com

📁 Project Structure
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

MISSING → not found

EXPOSED → server leaks version information

WARN → cookie flags incomplete

INFO → informational header

No exploitation or intrusive activity is performed — purely passive.

🔒 Why Security Headers Matter

Security headers:

Reduce clickjacking attacks

Reduce XSS risks

Enforce HTTPS usage

Prevent content-type sniffing

Limit browser features available to the page

Protect cookies

HeaderSentinel helps identify weak spots quickly.

📝 License

This project is open-source under the MIT License.

🤝 Contributing

Pull requests are welcome!

If you want:

More checks

Better reporting

HTML / Markdown report generation

CI/CD workflows
Just open an issue.

⭐ Support

If you find this tool useful, give the repository a star on GitHub!