# FUTURE_CS_01 - Vulnerability Assessment Report

## Project Overview

This project was completed as part of the Future Interns Cyber Security Internship. The objective of this assessment was to evaluate the security posture of a public website using passive and ethical testing techniques.

## Target Website

OWASP Juice Shop Demo

## Scope

* Publicly accessible website analysis
* Security header inspection
* Configuration review
* Passive security assessment
* No exploitation or intrusive testing performed

## Tools Used

* Browser Developer Tools
* Canva
* GitHub

## Findings

### 1. Missing Security Headers

**Risk Level:** Medium

Important security headers were not observed in the HTTP response. Missing headers may increase exposure to common web-based attacks.

### 2. Broad CORS Policy

**Risk Level:** Low

The website allows broad cross-origin resource sharing, which may increase security risks if not properly restricted.

### 3. Information Disclosure

**Risk Level:** Low

Certain response headers revealed infrastructure-related information that could assist attackers during reconnaissance activities.

## Recommendations

* Implement Content-Security-Policy (CSP)
* Add X-Frame-Options header
* Enable Strict-Transport-Security (HSTS)
* Restrict CORS access to trusted domains
* Reduce unnecessary information exposure

## Repository Contents

* Vulnerability_Assessment_Report.pdf
* Website Screenshot
* HTTP Headers Evidence
* README Documentation

## Conclusion

The assessment identified several low and medium-risk security observations. Implementing the recommended controls will improve the overall security posture of the website and reduce potential attack vectors.
