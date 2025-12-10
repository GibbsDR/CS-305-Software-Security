# CS-305-Software-Security
For this portfolio submission, I chose to include my Project Two – Artemis Financial Practices for Secure Software Report.
This artifact demonstrates my ability to refactor code securely, implement cryptographic hashing, configure HTTPS, generate SSL certificates, and perform vulnerability testing using industry-standard tools.

Reflection
1. Briefly summarize your client, Artemis Financial, and its software requirements.

Artemis Financial is a financial consulting company that creates customized financial plans for clients, including investments, savings, and insurance. The company needed to modernize its software security and required a secure method of verifying data transfers using a checksum. My task was to identify vulnerabilities, implement secure communication using HTTPS, and integrate a cryptographic hashing algorithm into their existing application.

2. What did you do well when you found your client’s software security vulnerabilities? Why is secure coding important?

I did well at identifying outdated or insecure components, implementing SHA-256 hashing, and enabling HTTPS to secure all communication. Secure coding is important because it protects sensitive financial data, reduces risk of attacks, and helps maintain the company’s trustworthiness and regulatory compliance.

3. Which part of the vulnerability assessment was challenging or helpful?

The dependency-check testing was the most challenging because it revealed many transitive vulnerabilities from third-party libraries. It was also helpful because it demonstrated how much risk can exist even when the direct code appears secure.

4. How did you increase layers of security? What would you use in the future to assess vulnerabilities?

I increased security by adding cryptographic hashing (SHA-256), enforcing HTTPS via SSL certificates, refactoring insecure code, and running automated static analysis with dependency-check. In the future, I would also use tools such as SonarQube, OWASP ZAP, or Snyk for deeper vulnerability scanning and continuous monitoring.

5. How did you verify the application was secure after refactoring?

I rebuilt and executed the application to ensure there were no runtime errors, validated checksum outputs, confirmed HTTPS was properly functioning, and reran the dependency-check report to ensure that no new vulnerabilities were introduced.

6. What resources, tools, or coding practices will be helpful in future work?

Key tools included Java Keytool for certificate generation, Maven dependency-check, and Spring Boot’s HTTPS configuration. Best practices such as input validation, principle of least privilege, secure hashing, and avoiding outdated dependencies will be very useful in future development.

7. What could you show to future employers from this assignment?

This artifact shows that I can:

Implement modern encryption and hashing algorithms

Configure secure HTTPS communication with certificates

Refactor insecure code

Perform a vulnerability assessment

Use automated security tools

Deliver production-quality, secure software

This demonstrates strong competency in secure coding and software security practices—skills valuable in real-world development roles.
