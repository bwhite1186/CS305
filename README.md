# CS305

**Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?**
   
Artemis Financial was my client, a financial services company that handles sensitive customer and financial information. The company needed to ensure that its software application was secure, particularly when transmitting and protecting sensitive data. The main issue I was asked to address was improving the application's security through encryption, secure communications, and software security practices. This included implementing a secure HTTPS connection, using cryptographic methods to verify data integrity, and making sure that the changes did not introduce additional vulnerabilities.

**What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?**
 
I think I did well at identifying areas where additional security could be implemented without unnecessarily changing the existing application or introducing additional dependencies. I focused on using established Java security libraries and implementing SHA-256 hashing, certificate generation, and HTTPS communications. I also made sure to run dependency checks before and after making changes so I could compare the results.

Coding securely is important because even small vulnerabilities can potentially expose sensitive information or give unauthorized users access to systems. For a company like Artemis Financial, protecting customer information is especially important because customers need to trust that their financial information is being handled responsibly. Strong software security helps protect that trust, prevents potential financial losses, and protects the company's reputation. Security is not just about protecting the application itself; it is also about protecting the long-term success of the business.

**Which part of the vulnerability assessment was challenging or helpful to you?**

One of the more challenging parts of this assignment was understanding the different cryptographic methods and how they serve different purposes. For example, encryption and hashing are not interchangeable. Encryption protects information by making it unreadable without the appropriate key, while hashing produces a value that can be used to verify whether information has been changed. Understanding that difference helped me better understand why SHA-256 was appropriate for verifying data integrity.

I also found working with certificates and configuring HTTPS helpful because it gave me a better understanding of how secure communications are established between a client and a server. It was useful to see how these concepts work together in an actual application rather than just reading about them.

**How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

I increased the layers of security by implementing several different security measures. I used SHA-256 hashing to generate checksums and verify data integrity, generated a certificate and PKCS12 keystore, and configured the Spring Boot application to use HTTPS instead of relying on an unsecured connection. I also used Java's existing cryptographic libraries rather than introducing additional dependencies.

In the future, I would continue using tools like OWASP Dependency-Check to identify potential vulnerabilities in third-party dependencies. I would also use manual code reviews and vulnerability databases, such as the National Vulnerability Database (NVD), to better understand reported vulnerabilities and determine whether they actually apply to the application. When deciding which mitigation techniques to use, I would consider the severity of the vulnerability, how it could affect the application, and the potential impact on the company's data and customers.

**How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

I used both functional testing and security testing to make sure my changes worked as expected. For the SHA-256 implementation, I tested the original input and then changed part of the input to confirm that the resulting checksum was completely different. This helped verify that the hashing functionality was working correctly.

I also confirmed that the application executed without errors and that the HTTPS configuration was working correctly. For security testing, I ran OWASP Dependency-Check against the original application to establish a baseline. After making my changes, I ran the dependency check again and compared the results. This allowed me to verify that my changes had not introduced any new reported vulnerabilities. The results showed no new vulnerabilities after refactoring.

**What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

Some of the most useful tools and resources from this assignment were Java's built-in cryptographic libraries, the Spring Boot application configuration, Maven, and OWASP Dependency-Check. I also gained experience generating certificates, working with PKCS12 keystores, configuring HTTPS, and using SHA-256 to verify data integrity.

One coding practice I would definitely carry forward is using existing, established libraries whenever possible instead of creating custom security solutions or adding unnecessary dependencies. I also think establishing a baseline before making code changes is extremely useful because it gives you something to compare against when testing afterward. These practices can help make future projects more secure while also making it easier to identify problems introduced during development.

**Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**

I would use this assignment as an example of my ability to work with software security in an existing application. Specifically, I would show the Java code where I implemented SHA-256 hashing, the certificate and keystore configuration, and the application.properties file showing how HTTPS was configured. I would also include the before-and-after OWASP Dependency-Check results to demonstrate that I understand the importance of testing changes rather than simply assuming they are secure.

I think this project demonstrates that I can identify security needs, implement appropriate solutions, and test my work to make sure the application continues to function properly. It also shows that I understand security is an ongoing part of software development rather than something that should only be considered at the end of a project.
