# CS-305 Software Security Portfolio

## Artemis Financial — Practices for Secure Software

**Portfolio artifact:** [CS305_Project_Two_REVISED_Report.docx](CS305_Project_Two_REVISED_Report.docx)

### 1. Client and requirements
Artemis Financial is a financial services client that wanted to improve the security of its software application. The project focused on identifying vulnerable dependencies, securing web communications, and demonstrating a SHA-256 checksum.

### 2. Identifying vulnerabilities and the value of secure coding
I successfully ran OWASP Dependency-Check and reviewed the resulting list of potential vulnerabilities. The scan identified five vulnerable dependencies and 57 potential vulnerabilities, so the results also show that security work remains. Secure coding protects data, reduces avoidable risk, and helps maintain customer trust and an organization's reputation.

### 3. Challenges and useful learning
Setting up and troubleshooting the SSL keystore and interpreting Dependency-Check results were challenging. I learned to use build output and scan reports as evidence rather than assuming a successful build means the application is free of vulnerabilities.

### 4. Layers of security and future mitigation
I configured HTTPS with a local self-signed certificate and used Java's SHA-256 hashing functionality for a checksum demonstration. HTTPS helps protect information in transit; a checksum can help detect changes when compared against a trusted expected value. In future work, I would combine software composition analysis, code review, automated testing, and current vulnerability advisories to prioritize and verify mitigations.

### 5. Functionality and security testing
I used the Maven build, checked the `/hash` endpoint at `https://localhost:8443/hash`, and compared the displayed checksum with the expected SHA-256 output. I ran OWASP Dependency-Check after the changes to look for vulnerable dependencies. That scan did not demonstrate that every vulnerability had been fixed, so further dependency updates and verification would be needed.

### 6. Useful resources and practices
Useful tools and resources included Java, Spring Boot, Maven, Java `keytool`, OWASP Dependency-Check, browser testing, and vendor documentation. Keeping security configuration explicit, not committing private keys, reading error messages carefully, and recording test results are practices I can use again.

### 7. Evidence for future employers
I could show employers the Practices for Secure Software Report and explain how I configured HTTPS, implemented SHA-256 hashing, tested the endpoint, and evaluated dependency scan findings. The report documents both my completed work and the security issues that still need attention.

### AI-use acknowledgment
I used OpenAI ChatGPT to help understand instructions, troubleshoot development issues, organize the reflection, and revise the report and README wording. I reviewed the outputs against the project work and remain responsible for the final submission.
