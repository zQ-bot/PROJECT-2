## Overview
This repository contains the documentation, scans, and simple PoC code used for the VAPT Mini Project 2. The target used in testing is an intentionally vulnerable web application for learning purposes only: `http://testphp.vulnweb.com`.

> ⚠️ **Do not** run these scans or exploit techniques against systems you do not own or do not have explicit permission to test.

## Repository Structure
VAPT-Project/
│
├── Scans/
│ ├── nmap_scan.txt
│ └── nikto_scan.txt
│
├── Exploits/
│ ├── custom_script.py
│ └── burp_requests.txt
│
├── Screenshots/
│ └── (Add screenshots here and reference in the report)
│
├── Report/
│ └── VAPT_Project_Report.docx
│
└── README.md

## Tools used
- nmap
- nikto
- Burp Suite (Community)
- Python 3 (requests)
- (Optional) Metasploit

## How to reproduce (safe learning instructions)
1. Clone this repo.  
2. Inspect the `Scans/` directory for the raw outputs.  
3. Open `Report/VAPT_Project_Report.docx` to view full documentation and PoC placeholders.  
4. Use Burp Suite to intercept requests from a browser pointed to the target only if you have permission.
________________________________________
3) Sample files you can copy into the repo
Scans/nmap_scan.txt (save file as shown; replace content with your actual output)
# Sample nmap output — replace with your run
Nmap scan report for testphp.vulnweb.com (xx.xx.xx.xx)
Host is up.

PORT    STATE SERVICE VERSION
21/tcp  open  ftp     vsftpd 2.3.4
22/tcp  open  ssh     OpenSSH 6.6.1
80/tcp  open  http    Apache httpd 2.2.15
443/tcp open  ssl/http Apache httpd 2.2.15
Scans/nikto_scan.txt (sample)
- Nikto v2.1.6
+ Target IP: xx.xx.xx.xx
+ Server: Apache/2.2.15 (CentOS)
+ /admin/: Admin page found
+ Missing HttpOnly flag on cookie
+ X-Powered-By header: PHP/5.4.16
Exploits/custom_script.py (simple safe script to demonstrate sending a POST; for demo only)
Save as Exploits/custom_script.py.
#!/usr/bin/env python3
"""
custom_script.py
Small, safe script to POST to a form field for testing (ONLY on authorized targets).
This is not an exploit — just demonstrates automating a request and printing response status.
"""

import requests

TARGET = "http://testphp.vulnweb.com"  # change to authorized target
ENDPOINT = "/search.php"  # example endpoint — change to an existent endpoint in your target

def main():
    url = TARGET + ENDPOINT
    data = {
        "search": "<script>alert('XSS-TEST')</script>"  # PoC payload for demonstration on test targets only
    }
    try:
        r = requests.post(url, data=data, timeout=10)
        print("Request URL:", url)
        print("Status Code:", r.status_code)
        print("Content length:", len(r.text))
        # Print a small portion of response (for demo)
        print("Response snippet:\n", r.text[:400])
    except Exception as e:
        print("Error:", e)

if __name__ == "__main__":
    main()
Exploits/burp_requests.txt (example placeholder)
# Save Burp intercepted request/response here (manually exported from Burp)
# Replace with real intercepted HTTP message if you want to include it.
________________________________________
4) How to assemble the GitHub repo & Word document quickly
1.	Create a repository called VAPT-Project.
2.	Add the folders: Scans, Exploits, Screenshots, Report.
3.	Paste the README.md into the repository root.
4.	Save custom_script.py, nmap_scan.txt, nikto_scan.txt, burp_requests.txt into their respective folders.
5.	Paste the large report into Word (VAPT_Project_Report.docx) and save into Report/.
6.	Add your screenshots to Screenshots/ and replace [INSERT SCREENSHOT X] placeholders in the report with the image file names and brief captions.
7.	Commit & push.
________________________________________
5) Quick checklist before submission
•	Replace all placeholders [Your Name], [Date], and target details with your own.
•	Replace sample scan outputs with your real outputs.
•	Add all screenshots to Screenshots/ and reference them in the report.
•	Verify custom_script.py is only used for authorized testing and does not perform destructive actions.
•	Confirm README links are correct.
•	Zip the repository or push to GitHub and share the repo link.
