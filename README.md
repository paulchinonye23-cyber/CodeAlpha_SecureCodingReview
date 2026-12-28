# CodeAlpha_SecureCodingReview

Secure code review of the OWASP PyGoat application, completed for the CodeAlpha Cyber Security Internship (Task 3).

## What was done
- Language reviewed: Python (Django and Flask)
- Application: OWASP PyGoat, an intentionally vulnerable training application
- Static analysis with Bandit 1.9.4 (130 potential issues: 23 High, 32 Medium, 75 Low)
- Manual code inspection to confirm that user input reaches the dangerous code
- Findings documented with evidence, impact and a recommended fix

## Main findings
- OS command injection (`shell=True`)
- Code execution through `eval()`
- Insecure deserialization (`pickle`) and unsafe YAML loading
- SQL injection from string-built queries
- Server-side request forgery (SSRF)
- Weak password hashing (MD5, SHA1) and hard-coded secrets
- Hard-coded API keys in source code
- Flask debug mode, binding to all interfaces and verbose error messages

## Files
- `Secure_Code_Review_Report.md`: the full report
- `bandit_report.txt`: full Bandit scan output
- `bandit_high.txt`: High severity results only
- `bandit_medium_up.txt`: Medium and High results

Secrets that appeared in the scan output were replaced with `[REDACTED_API_KEY]`.

## How to reproduce
    python3 -m venv venv
    source venv/bin/activate
    pip install bandit
    git clone https://github.com/adeyosemanputra/pygoat.git
    bandit -r pygoat -f txt -o bandit_report.txt

## Note
This was a static review of code built to be vulnerable. No live systems were tested.
