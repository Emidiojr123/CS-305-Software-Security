# CS-305 Software Security Portfolio

## Artemis Financial — Practices for Secure Software

### 1. Client and software requirements
Artemis Financial is a financial services company whose application needed stronger security. The goal was to protect sensitive information by improving secure communication and identifying potential software vulnerabilities.

### 2. Identifying vulnerabilities and the importance of secure coding
I used OWASP Dependency-Check to examine application dependencies for known vulnerabilities. I also worked on configuring HTTPS and producing a SHA-256 checksum. Secure coding helps protect customer information, reduce security risks, and maintain the company's reliability and customer trust.

### 3. Challenges and useful learning
Troubleshooting the SSL certificate configuration and understanding the dependency scan results were challenging. These tasks helped me gain experience reading errors, reviewing potential vulnerabilities, and testing software changes.

### 4. Layers of security and future mitigation
I configured HTTPS using a self-signed certificate and implemented SHA-256 hashing to create a checksum. For future projects, I would use OWASP Dependency-Check, dependency updates, secure coding guidance, and testing results to evaluate risks and prioritize mitigations.

### 5. Checking functionality and security
I built the project using Maven and tested the HTTPS endpoint in a browser, verifying that it returned a SHA-256 checksum. I ran OWASP Dependency-Check to identify potential dependency vulnerabilities. Some findings remained and would require additional review and remediation; a successful build or scan does not guarantee the software is free of vulnerabilities.

### 6. Useful tools, resources, and practices
I used Java, Spring Boot, Maven, Java keytool, Terminal, and OWASP Dependency-Check. Reading error messages, testing incrementally, reviewing dependency reports, and documenting findings are practices I can use in future work.

### 7. Work I could share with employers
I could show my Artemis Financial Practices for Secure Software Report, the HTTPS endpoint and SHA-256 checksum demonstration, and the vulnerability assessment report. Together, they illustrate my developing abilities in application security, testing, troubleshooting, and documenting technical work.

## AI tool acknowledgment
I used OpenAI's ChatGPT to help interpret instructions, troubleshoot technical issues, and organize and revise written explanations. I reviewed the output and remain responsible for the submitted work.
