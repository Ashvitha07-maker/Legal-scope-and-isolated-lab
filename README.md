# Legal Scope and Isolated Lab

## Project Overview

This project demonstrates the setup of a legally authorized and isolated cybersecurity practice environment. The objective is to understand lab security, define testing boundaries, and verify that a practice application is accessible only from the local computer.

## Objectives

- Understand legal scope and Rules of Engagement.
- Set up a local cybersecurity practice environment.
- Configure and verify network isolation.
- Document the lab architecture and configuration.
- Collect evidence of setup and verification.
- Maintain a structured lab inventory.

## Tools and Technologies

- Operating System: Windows
- Runtime: Node.js
- Browser: Google Chrome
- Practice Application: Vidyanta Notice Board
- Local Address: `127.0.0.1:4871`
- Firewall: Windows Defender Firewall
- Documentation: Microsoft Excel, PDF and Mermaid

## Lab Environment

The practice application runs locally on:

`http://127.0.0.1:4871`

The application was tested on the local computer. Isolation checks confirmed that the application responded through localhost and did not respond through the computer's Wi-Fi address during the recorded test.

## Isolation Verification

The following checks were performed:

1. Application availability on localhost.
2. Local listening address verification.
3. Network isolation verification.
4. Windows Firewall status verification.
5. Browser profile preparation.
6. Practice application data verification.
7. Clean baseline verification.

## Rules of Engagement

All activities are restricted to the locally owned practice application.

No external systems, unauthorized devices, real user accounts, or personal data are included in the testing scope.

Testing must stop if the application becomes accessible outside the authorized environment or unexpected data is encountered.

## Repository Structure

- `01-Lab-Diagram/` – Lab topology diagram.
- `02-Evidence/` – Screenshots and verification evidence.
- `03-Documentation/` – Rules of Engagement document.
- `04-Lab-Record/` – Lab inventory and progress workbook.

## Verification Results

- Node.js application setup: Completed.
- Application test suite: 10 tests passed.
- Local application access: Verified.
- Isolation checks: Passed.
- Rules of Engagement: Prepared and signed.
- Lab topology: Prepared.
- Evidence collection: Prepared.

## Conclusion

The project establishes a documented local cybersecurity practice environment with defined authorization boundaries and isolation checks. It provides a foundation for further ethical hacking and security assessment exercises within the approved lab scope.

## Disclaimer

This repository is intended only for educational purposes and authorized cybersecurity practice. All testing must remain within the explicitly approved scope.
