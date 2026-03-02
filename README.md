# Software-Security-Journal
portfolio submission

1. Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial is a financial services company that required a secure software application to protect sensitive client data, particularly financial and personal information transmitted through their system. The client needed assistance identifying and mitigating software vulnerabilities within their existing web application. The primary issue they wanted addressed was improving the security of their application by implementing encryption, secure communication protocols (HTTPS), checksum verification, and eliminating known dependency vulnerabilities. Because financial institutions handle highly sensitive information, ensuring data integrity, confidentiality, and availability was critical to their business operations and customer trust.

2. What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

When identifying vulnerabilities, I did well at carefully analyzing dependency reports and understanding the severity of the risks identified by OWASP Dependency-Check. I focused on reviewing the CVSS scores, understanding which vulnerabilities posed the greatest risk, and applying appropriate mitigation strategies such as updating dependencies and implementing suppression files when necessary. I also ensured secure communication by enabling HTTPS and validating certificate configuration.

Coding securely is important because vulnerabilities can lead to data breaches, financial loss, reputational damage, and legal consequences. Secure coding protects customer data, maintains system integrity, and reduces long-term maintenance costs. Software security adds value to a company by increasing customer trust, ensuring regulatory compliance, protecting intellectual property, and reducing the likelihood of costly security incidents. In financial services especially, strong security is essential to maintaining credibility and operational stability.

3. Which part of the vulnerability assessment was challenging or helpful to you?

The most challenging part of the vulnerability assessment was interpreting the dependency-check report and distinguishing between high-risk vulnerabilities and lower-risk or false-positive findings. Understanding how CVSS scores translate into real-world risk required careful review. However, this process was also the most helpful part of the assignment because it taught me how to think critically about security rather than just fixing issues blindly. Learning how to evaluate risk levels, research vulnerabilities, and determine appropriate mitigation strategies was valuable practical experience that I can apply in future development work.

4. How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased layers of security by implementing HTTPS using a self-signed certificate, enabling secure communication between client and server, verifying checksums to ensure data integrity, updating vulnerable dependencies, and configuring OWASP Dependency-Check to identify known security issues. These actions followed a defense-in-depth strategy, meaning security was strengthened at multiple levels rather than relying on a single solution.

In the future, I would continue using tools such as OWASP Dependency-Check, static code analysis tools, secure coding standards documentation, and CVE databases to assess vulnerabilities. I would also rely on industry frameworks such as OWASP Top 10 to prioritize risks. Mitigation decisions would be based on severity scores, exploitability, business impact, and compliance requirements.

5. How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

To ensure the application remained functional, I ran the application locally and verified that it operated correctly after implementing security changes. I confirmed secure communication by testing the HTTPS connection in the browser and validating the certificate details. I also reran OWASP Dependency-Check after refactoring to verify that previously identified vulnerabilities were resolved and that no new ones were introduced.

By testing functionality alongside security validation, I ensured that improvements did not break the application. This reinforced the importance of regression testing and continuous security monitoring when making code changes.

6. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

I used OWASP Dependency-Check to scan for known vulnerabilities, Maven for dependency management, Java keytool for certificate generation, HTTPS configuration for secure communication, and checksum verification techniques to maintain data integrity. I also referenced official Java security documentation and vulnerability databases to better understand encryption algorithms and industry best practices.

The coding practices that will be most helpful in future work include secure dependency management, validating third-party libraries, implementing encryption properly, using secure communication protocols, and applying layered security principles. These are transferable skills that apply to nearly all modern software development environments.

7. Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

From this assignment, I could show future employers my ability to conduct a vulnerability assessment, interpret security scan results, implement HTTPS and encryption, update and manage dependencies securely, and apply defense-in-depth principles. I can also demonstrate familiarity with OWASP tools, CVSS scoring systems, and secure coding practices within a Java and Spring Boot environment.

This project reflects my understanding of both development and security, which is increasingly important in modern software engineering roles. It demonstrates that I can not only write functional code but also evaluate and strengthen the security of an application, which is a critical skill in today’s threat landscape.
