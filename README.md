# PEN-TESTING-FOR-MEDIROZA-HOSPITALPENETRATION TESTING REPORT
WEEK 4 CAPSTONE PROJECT — MEDIROZA GENERAL HOSPITAL (SIMULATED TARGET)
W4-CAPSTONE-FINAL  |  CYBERSECURITY  |  NETWORKWALKS

Assessor	Ilemobayo John Oluwaseun
Cybersecurity Intern, Batch B084
Mentor / Reviewer	Sir Waqas Karim (CCIE)
Target System	https://medirozahospital.com  (199.188.201.16)
Assessment Date	24 November 2026
Tech Stack	Mediroza CMS 1.4.2 / LiteSpeed Web Server
Scope & Status	Black-Box (Simulated Educational Target) | Findings Only
Target provided by NetworkWalks for the Week 4 capstone project. It is not a real organisation; all staff, patient and shareholder data shown is synthetic training data generated for this lab.
1. Liability Disclaimer
I have performed these activities only on the simulated target provided by Networkwalks for this capstone project. All material here is for education and research purposes only. Do not use anything from this report to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse of these techniques against a real system can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.
Target and data: Mediroza General Hospital, its staff, patients and shareholders do not exist. The domain, data and vulnerabilities were built by Networkwalks as a training environment for this internship. All names, salaries, national ID numbers and medical results shown or referenced in this report are synthetic.
Redaction note: Where this report refers to staff national ID numbers, the values themselves are withheld, consistent with how such data would be handled for a real client even though this target is simulated.
2. Executive Overview
A black-box security assessment was carried out against medirozahospital.com to identify exploitable weaknesses and evaluate the site's overall security posture. The assessment identified 8 security findings: 3 Critical, 1 High, 1 Medium, 2 Low and 1 Informational. The most serious issues were an SQL injection in the Patient Portal login that fully bypassed authentication, and a publicly browsable directory that exposed a database backup containing confidential staff salary records and shareholder ownership details. The three patient laboratory reports reached through the bypass were protected only by weak, dictionary-crackable passwords.
CRITICAL	HIGH	MEDIUM	LOW	INFORMATIONAL	TOTAL
3	1	1	2	1	8
3. Summary of Identified Vulnerabilities
#	Vulnerability / Weakness	Severity	Affected Component & Key Impact	Status
1	Directory Indexing Enabled	CRITICAL	/old/ — exposes an internal directory listing publicly	Open
2	Sensitive Database Backup Exposed	CRITICAL	/old/mediroza_db_backup_2019.sql — full leak of staff salaries, national IDs and shareholder records	Open
3	SQL Injection (Authentication Bypass)	CRITICAL	Patient Portal login — payload admin'-- bypasses login without valid credentials	Open
4	Weak Passwords on Exposed Patient PDFs	HIGH	/patient/ — patient_report_1-3.pdf protected by dictionary-crackable passwords; patient data leaked	Open
5	No Web Application Firewall Detected	MEDIUM	Site-wide — wafw00f's generic detection found no WAF in front of the application	Open
6	Server Software Disclosure	LOW	HTTP headers — reveals LiteSpeed as the web server	Open
7	CMS Version & Database Name Disclosed	LOW	Exposed backup file comments — reveals Mediroza CMS 1.4.2 and database name mediroza_hr	Open
8	Stale Backup Retained for Years	INFORMATIONAL	/old/ — backup content dated 27 Aug 2019, left reachable up to the 2026 assessment	Open
4. Methodology, Scope & Tools
Scope: In scope was the public web application at medirozahospital.com and its directly associated web infrastructure. No social engineering or denial-of-service testing was performed, and no systems outside this target were tested.
Phases: Reconnaissance (passive information gathering), manual application testing (authentication and access-control checks), and post-exploitation (data extraction and password recovery on the material reached through the vulnerabilities found).
Tool	Purpose
Kali Linux	Testing environment (VirtualBox VM, snapshot labelled "PEN TEST")
whois	Domain registration lookup
nslookup	DNS name resolution
curl	HTTP header inspection and directory-listing retrieval
wafw00f	Web Application Firewall detection
Firefox	Manual application testing (login forms, patient portal, downloads)
Networkwalks Hash Calculator	Extracts a crackable $pdf$ hash from a password-protected PDF
Networkwalks Password Cracker	Dictionary-based PDF password recovery
5. Findings and Proof of Exploitation
5.1 Reconnaissance
5.1.1 DNS Resolution
nslookup medirozahospital.com
•	The domain resolved to 199.188.201.16 via DNS server 8.8.8.8 (non-authoritative answer).
 
Figure 1: Nslookup resolving medirozahospital.com
5.1.2 WHOIS (issue encountered)
whois medirozalhospital.com
•	The lookup returned "No match for domain 'MEDIROZALHOSPITAL.COM'."
•	The command was typed with an extra letter (medirozaL instead of mediroza), so no registration data was retrieved. This was caught during review; the lookup should be repeated against the correct spelling, medirozahospital.com, before the methodology can be considered complete.
 
Figure 2: WHOIS lookup against a mistyped domain, returning no match
Why it matters: This did not reveal anything about the target; it is recorded here as a testing note. A single mistyped character is enough to make a reconnaissance step silently fail, which is why command output should always be read carefully rather than assumed to have worked.
5.1.3 HTTP Headers & Web Server Fingerprint
curl -I --max-time 15 https://medirozahospital.com
•	HTTP/2 200. server: LiteSpeed. x-turbo-charged-by: LiteSpeed.
•	content-type: text/html, last-modified: Fri, 04 Sep 2026 02:03:12 GMT, accept-ranges: bytes, content-length: 5445.
 
Figure 3: Curl -I output for medirozahospital.com
Why it matters: The server header discloses that the site runs on LiteSpeed, which narrows down the kind of server-level vulnerabilities and default configurations an attacker would check next.
5.1.4 Web Application Firewall Detection
wafw00f medirozahospital.com
•	Wafw00f v2.4.2's generic detection found no WAF in front of https://medirozahospital.com, after 7 requests.
 
Figure 4: Wafw00f reporting no WAF detected
Why it matters: With no WAF in the way, malicious-looking requests (such as the SQL injection payload in Finding 5.2) reach the application directly, with no filtering layer to slow an attacker down or raise an alert.
5.1.5 Manual Site Review
•	The homepage advertises general hospital services and links to two login forms: Patient Portal and Staff Login.
•	A directory named /old/ was found to be browsable (see Finding 5.3), leading to the exposed database backup.
 
Figure 5: Mediroza General Hospital public homepage
5.2 SQL Injection — Patient Portal Authentication Bypass
Severity: CRITICAL
The Patient Portal login form accepts the classic SQL comment-injection payload in the username field.
Payload used:
Username: admin'--      Password: admin'--
•	Entering admin'-- in the username field (with any password) logged straight into the portal, with no valid credentials.
•	This matches the standard pattern: if the backend builds a query such as SELECT * FROM users WHERE username='$user' AND password='$pass', the payload closes the username string and comments out everything after it, including the password check.
 
Figure 6: Patient Portal login form with the admin'-- payload entered in both fields
Result: 
•	The login succeeded and loaded "My lab reports", listing three confidential patient pathology reports available for download with no further checks.
 
Figure 7: Patient Portal reports page reached after the authentication bypass
Staff Login — tested, not reproduced: 
•	A login attempt against the separate Staff Login form (/staff/login.php) returned "Invalid username or password." This report does not confirm whether the same payload was tried there; the form should be retested with the same and other injection payloads before concluding it is safe.
 
Figure 8: Staff Login form rejecting a login attempt
Impact: Full unauthenticated access to the Patient Portal and the confidential medical records reachable from it.
5.3 Directory Indexing & Exposed Database Backup
Severity: CRITICAL
curl -s https://medirozahospital.com/old/
•	The /old/ directory returns a full, browsable file listing rather than a 403 or 404 response.
•	It exposes one file: mediroza_db_backup_2019.sql (7 KB), downloadable without any authentication.
 
Figure 9: Browser view of the browsable /old/ directory listing mediroza_db_backup_2019.sql
 
Figure 10: Raw curl output of the /old/ directory listing
Timestamp note: The server reports this file's last-modified date as 04 September 2026, which is simply when the lab environment was set up. The backup's own internal comment records its real backup date as 27 August 2019 (see 5.4), so the server's file date should not be read as the backup's age.
Impact: Anyone with the URL can download the full database backup with no exploitation required beyond browsing to the directory.
5.4 Confidential Staff & Shareholder Data Exposure
Severity: CRITICAL
The downloaded backup's own header comments identify it as follows:
-- mediroza_db_backup_2019.sql -- Mediroza General Hospital - internal database backup -- Generated by Mediroza CMS 1.4.2 backup module -- Host: localhost   Database: mediroza_hr -- WARNING: contains confidential staff and shareholder records -- Backup date: 2019-08-27 02:14:03
The file contains two tables in full:
Table: staff (30 records)
•	Fields exposed: full name, job title, department, email, phone, national ID number, monthly salary (ZAR), date joined.
•	Monthly salary range: R19,000 - R160,000.
•	Top earners: Medical Director (R160,000), Chief Financial Officer (R152,000), Chief Pathologist (R138,000).
•	Departments represented include Management, Finance, IT, Human Resources, and clinical areas such as Cardiology, Pediatrics, Emergency & Trauma, Diagnostics and Pharmacy.
Job Title	Department	Monthly Salary (ZAR)	National ID
Medical Director	Management	R160,000	[REDACTED]
Chief Financial Officer	Finance	R152,000	[REDACTED]
Chief Pathologist	Diagnostics Lab	R138,000	[REDACTED]
Receptionist (lowest-paid record)	Front Office	R19,000	[REDACTED]
Note: This is a sample of 4 of the 30 exposed staff records, chosen to show the range of the data. Full names, emails and phone numbers were also exposed for all 30 staff members; they are omitted here along with the national ID numbers, which this report withholds entirely.
Table: shareholders (10 records)
•	Fields exposed: shareholder name, share percentage, shares held, share class. Total shareholding exposed: 100%.
Shareholder	Share %	Shares Held	Share Class
Dr. Rajesh Naidoo	18.0%	180,000	Ordinary
Cedar Health Holdings (Pty) Ltd	15.0%	150,000	Ordinary
Dr. Johan van der Merwe	12.0%	120,000	Ordinary
Reddy Family Trust	11.0%	110,000	Ordinary
Thabo Molefe	10.0%	100,000	Ordinary
Sarah Botha	9.0%	90,000	Ordinary
Dr. Ahmed Kara	8.0%	80,000	Preferential
Naledi Zulu	7.0%	70,000	Ordinary
Michael Roberts	6.0%	60,000	Ordinary
Dr. Vikram Chetty	4.0%	40,000	Preferential
Impact: Complete exposure of confidential HR, payroll and corporate ownership data for the organisation, retrievable by anyone who finds the /old/ directory.
5.5 Weak Passwords on Exposed Patient PDF Reports
Severity: HIGH
The three patient pathology reports reached through the authentication bypass (5.2) were downloaded and were all password-protected.
 
Figure 11: The three patient report PDFs downloaded via Firefox
Recovery method: For each PDF, the Networkwalks Hash Calculator was used to extract its $pdf$ hash, which was then submitted to the Networkwalks Password Cracker for a dictionary attack.
 
Figure 12: Networkwalks Password Cracker: hash loaded, ready to run the dictionary attack
•	patient_report_1.pdf (Lab Ref LR-2024-1187, patient Sipho Dlamini): password recovered as 123456, matched after 1 of 100 attempts.
•	patient_report_2.pdf (Lab Ref LR-2024-1192, patient Priya Reddy): password recovered as password, matched after 2 of 100 attempts.
•	patient_report_3.pdf (Lab Ref LR-2024-1205, patient Emily Thompson): password recovered as !@#$%^&, matched only after the dictionary attack had tried all 4,614 words in the list. This password looks far stronger than the other two, but it was still present in the wordlist used, so it offered no real protection.
 
Figure 13: Password recovered for patient_report_1.pdf: 123456
 
Figure 14: Password recovered for patient_report_2.pdf: password
 
Figure 15: Password recovered for patient_report_3.pdf: !@#$%^&, found at 100% of the wordlist
Decrypted content: 
 
Figure 16: Decrypted patient_report_1.pdf: pathology results for Sipho Dlamini
 
Figure 17: Decrypted patient_report_2.pdf: pathology results for Priya Reddy
 
Figure 18: Decrypted patient_report_3.pdf: pathology results for Emily Thompson
Impact: Password protection on these medical documents provided no meaningful confidentiality. Any attacker obtaining the files could recover all three passwords using only a small, generic wordlist, and gain access to patient names, dates of birth, referring doctors and lab results.
6. Attack Chain
The findings above can be combined into one path an unauthenticated attacker could follow, and a second, independent path to the same severity of impact:
Path A — Patient data via authentication bypass
•	Public website
•	Patient Portal login form found
•	SQL injection payload admin'-- entered
•	Authentication bypass → Patient Portal reports page
•	3 confidential PDFs downloaded
•	PDF passwords recovered via dictionary attack
•	Patient medical data exposed
Path B — Staff and shareholder data via directory indexing
•	Public website
•	/old/ directory found to be browsable
•	mediroza_db_backup_2019.sql downloaded with no authentication
•	Full staff and shareholder tables extracted
•	Salary, national ID and ownership data exposed
Both paths require only a browser or a single HTTP request; neither needs specialised exploitation tools.
7. Remediation Priorities
Priority 1 — SQL Injection in Patient Portal Login (Finding 5.2)
Action: Refactor the authentication query to use parameterised statements (prepared statements) and add strict server-side input validation on both the Patient Portal and Staff Login forms.
Priority 2 — Directory Indexing & Exposed Backup (Findings 5.3 and 5.4)
Action: Immediately delete the backup file from the web root, store backups offline with strict access controls, and disable directory indexing across the web server.
Priority 3 — Weak PDF Passwords on Patient Reports (Finding 5.5)
Action: Enforce authenticated, access-controlled delivery of patient documents and require strong, high-entropy passwords (or move away from password-protected PDFs toward authenticated downloads) for anything containing medical data.
Other recommendations
•	Deploy and tune a Web Application Firewall in front of the application (Finding 5.5 above shows none is currently present).
•	Remove or mask version-identifying headers and strings (LiteSpeed, Mediroza CMS 1.4.2) where practical.
•	Review backup retention: this backup was nearly 7 years old and should have been deleted or archived offline long before this assessment.
•	Re-test the Staff Login form specifically for SQL injection, since this assessment did not confirm it either way.
8. Positive Observations
•	Patient reports were at least password-protected rather than stored in the clear, even though the passwords chosen were weak.
•	The Staff Login form did not accept the tested login attempt, unlike the Patient Portal.
•	The site serves HTTP/2 over HTTPS with a valid certificate (confirmed by the curl output showing a successful HTTPS connection).
9. Limitations & Lessons Learned
•	The WHOIS lookup was run against a mistyped domain and returned no data; it should be repeated against the correct spelling.
•	The Staff Login form was not confirmed vulnerable or safe; only one failed attempt was recorded, with no detail on the exact payload tried.
•	No automated vulnerability scanner, port scan or subdomain enumeration was run against this target during this assessment; findings here come only from manual reconnaissance, manual application testing, and the two Networkwalks cracking tools.
•	As with the SQL injection payload, a single typo (as in the WHOIS command) can make a step silently fail or look like a dead end. Checking output carefully, rather than assuming a command worked, was one of the clearest lessons of this capstone.
10. Conclusion
This capstone assessment showed how a single SQL injection vulnerability, combined with weak document passwords and a publicly browsable directory containing an old backup, can together expose an organisation's most sensitive data: confidential patient medical records, staff salaries and national ID numbers, and shareholder ownership details.
None of the two attack paths required specialised tools. A browser, a single crafted login payload, and two free Networkwalks web tools were enough to reach data that should have required valid credentials and strong encryption to access. This is the clearest lesson of Week 4: vulnerabilities are rarely dangerous on their own, but a few modest issues, chained together, can add up to a complete compromise.
I also learned, again, the value of checking my own output carefully: a single mistyped character in a WHOIS lookup produced a confident-looking "no match" result that had nothing to do with the target itself.
11. Evidence Index
Figure	Description	Source file
Figure 1	Nslookup resolving medirozahospital.com	nslookup_mediroza_hospital.png
Figure 2	WHOIS lookup against a mistyped domain, returning no match	whois_medirozal.png
Figure 3	Curl -I output for medirozahospital.com	curl_initial.png
Figure 4	Wafw00f reporting no WAF detected	wafwoof_mediroza.png
Figure 5	Mediroza General Hospital public homepage	mediroza_homepage.png
Figure 6	Patient Portal login form with the admin'-- payload entered in both fields	sql_log.png
Figure 7	Patient Portal reports page reached after the authentication bypass	staff_portal_logged_in.png
Figure 8	Staff Login form rejecting a login attempt	not_logged_in.png
Figure 9	Browser view of the browsable /old/ directory listing mediroza_db_backup_2019.sql	backup_2019_old.png
Figure 10	Raw curl output of the /old/ directory listing	old_directory.png
Figure 11	The three patient report PDFs downloaded via Firefox	pdfs_downloaded.png
Figure 12	Networkwalks Password Cracker: hash loaded, ready to run the dictionary attack	pdf_1_cracker.png
Figure 13	Password recovered for patient_report_1.pdf: 123456	pdf_1_cracked.png
Figure 14	Password recovered for patient_report_2.pdf: password	PDF_2_CRACKED.png
Figure 15	Password recovered for patient_report_3.pdf: !@#$%^&, found at 100% of the wordlist	PDF_3_CRACKED.png
Figure 16	Decrypted patient_report_1.pdf: pathology results for Sipho Dlamini	PDF_1_CONTENT.png
Figure 17	Decrypted patient_report_2.pdf: pathology results for Priya Reddy	pdf_2_content.png
Figure 18	Decrypted patient_report_3.pdf: pathology results for Emily Thompson	pdf_3_opened.png
- End -
Author
Ilemobayo John Oluwaseun
Cybersecurity Intern, Batch B084 — Networkwalks Cybersecurity Internship
Disclaimer
This assessment was conducted against a simulated target provided for educational purposes as part of the Networkwalks Cybersecurity Internship. Do not perform penetration testing against any system without explicit written authorisation.
