## Introduction

The IE Bank Corp Bank Account Management System is being developed with the purpose of providing a more secure, scalable, and user-friendly platform for user to be able to manage there bank accounts. This system will allow users to create, retrieve, update, and delete their bank accounts with a smooth functionality. The project includes a robust backend, a responsive frontend, and secure data storage using Azure’s cloud infrastructure.

The IE Bank Corb web application is an online platform where users are able to manage their bank accounts. An addition functionality has been added to the system where the users are now able to add a country field every time they create a new bank account. The reason behind this update is to improve account management and expand the range of information collected during the account creation process.

### General System Description
The system is comprised of the following key components:

1. Backend API Services:
The backend of this system is developed using Python and the Flask framework. It includes API services in order to handle core bank account operations such as creating, updating, retrieving, and deleting accounts. The API layer then interacts with the PostgreSQL database hosted on Azure for secure data management. The backend also implements authentication and authorization mechanisms to ensure that only authenticated users can access sensitive information.

1. Frontend Application:
The frontend of the system is developed using Vue.js and BootstrapVue, it offers a functional and user-friendly interface for customers and users to interact with the bank’s services. The frontend allows users to perform actions like viewing account details, creating new accounts, and modifying existing account information. 

1. Database Management:
Azure PostgreSQL Server is used in the system to ensure secure and scalable storing of the user's data. All customer and account-related data is securely stored and managed in the database, that data is completely deployed and managed via Azure’s cloud infrastructure. The database ensures data consistency, integrity, and security.

1. Cloud Infrastructure & Deployment:
The whole application including the frontend, backend, and database, is hosted on Microsoft Azure. The infrastructure is managed using Azure Bicep templates for Infrastructure as Code (IaC).The Automated deployments are done for both  Development and User Acceptance Testing (UAT) environments, it uses GitHub Actions for easier and continuous integration and continuous delivery (CI/CD). For the UAT environment, the capacity includes an Azure PostgreSQL Flexible Server (Standard_B1ms tier) and an Azure App Service Plan for Linux (Basic Service Plan, B1 tier).

1. Automated Testing and Quality Assurance:
The system incorporates a very strong and efficient testing framework to ensure that code changes do not introduce regressions. Pytest is used for backend unit and functional tests, Jest and Vue are both used for testing the frontend. Both the frontend and backend are integrated with GitHub Actions.

1. Security and Compliance:
The system ensures compliance with industry-standard security protocols. It incorporates data encryption, secure API access, and proper session management to prevent unauthorized access. The infrastructure is designed to comply with GDPR regulations and PCI DSS standards, given the sensitivity of customer banking data.

1. Development and UAT Environments:
The system is deployed in two main environments:

* Development: Used by the development team to implement and test new features. The Automated workflows using github actions deploy new changes to this environment for continuous integration.
* User Acceptance Testing (UAT): This environment is used for final testing before the system is deployed to production. UAT is an environment that very acts very similarly to actual production environment. Automated workflows are triggered for this environment upon pull requests to the main branch, ensuring that all changes are properly validated before final deployment.

The new functionality includes:
* Displaying a home page when a user accesses the root URL.
* Allowing users to add a new "country" field while creating a bank account.

The primary objectives of this project are:
* To enhance account management functionality by adding a "country" field.
* To improve the test coverage of the backend API by writing unit and functional tests.
* To introduce monitoring capabilities through Azure Application Insights.
* To establish a UAT environment for pre-production testing.


### System Context

The IE bank account management system is basically a web-based application, it will run a client-server architecture, the system will consist of a front-end interface (website) and a back-end API that will connect to a PostgreSQL data base where the user’s data will be managed. 

The users can access the system in order to view their bank account details and the expected amount of users when the system is launched would be around 1000 concurrent users. The system should be ready and scalable enough to support growth over the next couple of years. 

Relevant software components:
* Front-end: Vue.js and BootstrapVue
* Back-end:  Python with the Flask framework, Node.js 
* Database: PostgreSQL for storing user data 
Its important that the system integrates monitoring services (Azure Application) in order to track the system’s performance and error handling. 

### Assumptions

* Availability of hardware & software platform: The infrastructure will be hosted in a cloud environment  (Microsoft Azure) with resources (CPU, memory, and storage) to make sure the system can handle the expected user load. 
* Availability of workers: It is assumed that a team of developers, testers, and DevOps engineers will be available to complete and test the system by the deadlines. 
* Availability of equipment: Development and testing operations will be done using already existing cloud services and suitable environments. 
* Country field data: It is assumed that the country names list valid for account creation is standardized and previously provided by a predefined list 
* Third-party integration: Assumes that Azure Application Insights will operate smoothly and will be integrated with no compatibility issues.

### Contraints

* Standards: there are certain safety standards that the system must abide with. Data encryption is essential for sensitive user information as well as following certain authentication protocols. 
* Schedule: The system needs to be completed and deployed in the UAT environment within 3-4 months.
* Budget: Development should be done using open-source tools as much as possible. The use of Azure Insights helps stay within the budget limits of deployments. 
* Preferred Software Programming Language(s): JavaScript (Node.js) will be used for the back-end and HTML/CSS/JavaScript will be used for coding the front-end of the system.
* Required Development Tools: GitHub flow will be implemented because the branch-based workflow will be used as a strategy. When it comes to monitoring and hosting the application, azure must be used. 
* Security Requirements: All user data must be encrypted using HTTPS, its important that the system must comply with general data protection regulations.
* Policy and Regulation: The system must adhere with general local and international banking regulations and data privacy laws. this is because the system is dealing with sensitive client data and privacy is very important. 

## Software Requirements
### Functional requirements
1. User Registration: Simple page where users can create a new account by providing specific personal details (name, email, phone number) and uploading valid identity documents. 
1. Login and Authentication: Users should be able to log in to their account using their email and password. The system will support multi-factor authentication (MFA) to ensure extra safety. 
1. Password Reset: Users can reset their password by receiving a password reset link directly through email. 
1. Account Management: Users must be able to view different elements in their accounts such as viewing current balances, transaction history, and account settings. 
1. List All Accounts: Administrators can view all created accounts in a structured format.
1. Login/Authentication: Users must log in securely before accessing account details.
1. API for External Systems: Expose REST APIs for external systems to integrate with the bank account management system.
1. Frontend Dashboard: The application will feature a Vue.js-based dashboard for managing accounts.
1. Data Validation: Ensure that all user inputs are validated for correctness and security.
1. Error Handling: Provide meaningful error messages in case of failures.
1. Database Encryption: Store sensitive user data (such as account numbers) securely in the database.
1. Deployment Automation: Automate the deployment process using GitHub Actions.
1. Environment Separation: Development and UAT environments must be isolated with different credentials and database instances.
1. Session Timeout: Implement session management with automatic timeouts for inactive users.
1. Audit Logging: Track user actions (e.g., account creation, deletion) for audit purposes.
1. Backup and Restore: Support backup and restore functionality for the database.
1. Cross-Origin Resource Sharing (CORS): Enable CORS to allow frontend-backend communication.
1. Database Scalability: Ensure the database can scale horizontally with increasing account data.
1. Performance Monitoring: Provide real-time performance monitoring using Azure's built-in tools.
1. Responsive UI: Ensure the frontend works seamlessly across devices.

### Non-functional requirements

#### Security

1. Role-Based Access Control (RBAC): Implement access control to restrict unauthorized access to the different parts of the system.
1. SSL Encryption: All web traffic between the users and the system will be encrypted using SSL/TLS.
1. Database Security: PostgreSQL must have restricted access, encryption in transit and at rest.
1. Azure Active Directory (AAD) Integration: Allow authentication using Azure AD for internal users.
1. Environment-Specific Secrets: Store all sensitive information in environment-specific secrets using GitHub Secrets and Azure Key Vault.

#### Availability and reliability

1. On Going System Availability: It is important that the system is operating at all times with a guaranteed uptime of 99.9% to make sure that the users can access their accounts all the time. 
1. Scheduled Maintenance: The system should be upgraded frequently, and so it’s important to run maintenance for example, between 2:00 AM and 4:00 AM) to minimize disruption for users. 
1. Redundancy: Important components need to be replicated in case of any failures, this ensures high availability in case of any malfunctions.
1. Automatic Backup Servers: In case of any server malfunctions the system should automatically recover the backup servers to ensure that the user’s experience is not affected, this is guaranteed when working with Azure as part of the third-party integration.
1. Error Detection: The system needs to make sure that it can detect any errors in the system and make sure it can recover from them without any major disruptions.

#### Recoverability

1. Recovery Time Objective (RTO): the system should recover the services within 30 minutes max of a failure and to make sure that the downtime and damage is minimal. 
1. Recovery Point Objective (RPO): data backup should be very frequent to ensure that no data is lost due to failure, in the event of a failure, the system should recover with no more than 5 minutes of data loss. 
1. Automated Backup System: The system must perform backups automatically of important data every 15 minutes and store them in a secure. Recovery Testing: the systems response to recovery needs to me frequently tested to make sure its running smoothly. 
1. Failover: The system should have recovery sites in different geographical locations to ensure data integrity in case of failures.

#### Business Continuity

1. Service Identification: The system must prioritize critical banking services (e.g., account access, transactions) that must remain operational during a failure. 
1. Business Continuity Plan (BCP) Testing: A full continuity plan must be tested regularly (twice a year) to ensure the system can continue functioning during any major malfunction 
1. Remote Access: If a major failure occurs, keys are requested by managers to ensure secure access to perform recovery without physical presence. 
1. Communication: Communication needs to be done between employees and users where the system can notify both parties in case of failure.
1. Third-Party Management: It’s important to ensure than any third party services used for cloud hosting and deployment have their own business continuity plans to make sure there is no risk from external failures.

#### Cost management

1. Monitoring the Budget: Its essential that the system monitors the overall project and the different business expenses to make sure the predefined budget is under control.
1. Cost predictions: The system bust be able to predict future expenses based on current trends and work on adjusting the budget based on future predictions. 
1. Optimizing Cloud services: The system should automatically scale features in order to minimize the cloud costs. 
1. Up-to-Date Cost Reports: detailed cost reports must be generated regularly regarding different components of the system to make sure the budget is met and everything cost-wise is controllable. Such as software licenses and cloud infrastructure/environments. 
1. Smart Cost Allocation: The system must allocate specific costs to specific projects, departments, or teams, making sure that the costs are tracked and expenses are measured across the different projects and departments.

#### System maintenance and support

1. Automated Monitoring and Alerts: The use of Azure Monitor and Application Insights is important to provide real-time monitoring of performance, availability, and error logs. 
1. Scheduled Maintenance Windows: Regular updates need to be done on parts of the system without impacting user access, that is done through maintenance windows. It’s important to make sure that the updates are communicated to the users beforehand. 
1. Tracking and Resolution: It is important that users are able to report issues, and so, the system must be able to categorize the issues sent by users and resolve them in a timely manner. 
1. Data Backup: The recovery time objective (RTO) should take 1 hour maximum. The recovery point objective (RPO) should ensure minimal data loss (no more than 15 minutes of transactional data). 
1. Scalable Support Team: The system must ensure that support is available 24/7 to address user issues, with the ability to scale the support team during high-usage periods.

## Software modelling

### Use Case and Sequential model
**USE CASE 1: USER REGISTRATION**

Summary : A new user creates an account by entering personal details and a password.

Basic Flow:
1. User begins registration.
1. System asks for personal information and password.
1. User submits information.
1. System validates the user’s details.
1. System saves the user’s account information.
1. The system creates a log in page and welcomes the user.

Alternative: The user name already exists, where the system will ask the user to enter another username.

Preconditions: None.

Postconditions: The user account is created and the user can successfully log in.

Business Rules: Access level depends on the user's location and the status of their account.

**SEQUENCE DIAGRAM**

<img width="779" alt="Screenshot 2024-10-05 at 4 31 43 PM" src="https://github.com/user-attachments/assets/4c138029-37b3-438f-924c-703aa2212f50">


**USE CASE 2: CREATE BANK ACCOUNT**

Summary : The user creates a bank account by submitting the required information.

Basic Flow:
1. User selects "Create new account".
1. System asks specific account information: Account name, type, number, country ...
1. User submits information.
1. System validates the user’s details.
1. System stores the account details and creates the account. 

Alternative: The user submitted invalid account details, the system will ask the user to resubmit the form again.

Preconditions: User must be logged in.

Postconditions: A new account is created and the user can use it successfully.

Business Rules: Account type and country inputted must be valid.

**SEQUENCE DIAGRAM**

<img width="464" alt="Screenshot 2024-10-05 at 4 41 03 PM" src="https://github.com/user-attachments/assets/082774cc-5451-4cc9-b010-cb419a1f00cd">

**USE CASE 3: ADDITION OF COUNTRY INTO AN ALEADY EXISTING ACCOUNT**

Summary : The user adds the country option into an already existing account. 

Basic Flow:
1. User selects an existing account.
1. Users edit the country field.
1. System validates the country.
1. System updates the account information.

Alternative: The user submitted invalid country, the system asks the user to submit a valid country.

Preconditions: User must be logged in.

Postconditions: Account information is updated with country field.

Business Rules: The country must be within the bank's supported region. 

**SEQUENCE DIAGRAM**
![use case 3](https://github.com/user-attachments/assets/d1981373-d8ff-49e0-a592-b9a0ae977680)

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->


### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->
<img width="907" alt="Screenshot 2024-10-05 at 4 22 20 PM" src="https://github.com/user-attachments/assets/f52c4f4a-d019-4155-8fc4-8e497e9e8e0e">

### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->



## Design

### Infrastructure Architecture design

<img width="723" alt="Screenshot 2024-10-10 at 6 16 25 PM" src="https://github.com/user-attachments/assets/b37996a9-5ad1-47d3-8755-8bfb258eacb8">


<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->

### Environments design

The system will run in 3 main environments: 

**1.local developments environment:**
The local development environment is mainly used by developers, where they write, debug and test the code in an isolated system. This makes sure that the developers editing doesn’t impact the live environment. The local environments should very closely mimic the cloud environment as well. 

**Components: **

* Operating System: macOS, Linux, or Windows 

* Frontend Development: 
**Framework: **
1. Vue.js 
1. Node.js (v18.17.1) 
1. Package Manager: npm 

* Backend Development: 
**Framework: **
1. Flask (Python 3.11.5) 
1. SQLAlchemy for ORM 
1. SQLite for lightweight database during development 

* Version Control: Git 
* Environment Variables: Defined in .env files to configure API URLs, database connections. 

**2.cloud developments environment:**
Its mainly used to test the system on a cloud platform and be as close to a real production-like setup as possible. The developers integrate and test different features in a more realistic environment than the local one. This environment also for testing between services like the frontend and backend. 

**Components:** 

* Cloud Platform: Azure 

* Frontend: 
1. Deployed on a platform like Azure App Service 

* Backend: 
1. Flask application deployed on Azure App Services 
1. PostgreSQL for database. 

* CI/CD Pipelines: 
1. Automated testing and deployment pipelines using GitHub Actions 

**3.User Acceptance Testing (UAT) Environment:**
The UAT is used by stakeholders, business analysists (user/customer) in order to validate that the system meets the requirements. It’s a production-like environment. However, design specifically for testing and validation prior to deployment. 

**Components:**

* Frontend: 
1. Hosted on the same cloud platform (e.g., Azure App Services). 

* Backend:
1. Flask application 
1. PostgreSQL database that uses test data. 

* Environment Variables: 
1. UAT-specific environment variables to separate this environment from production. 

* CI/CD Pipelines: 
1. The environment is automatically updated when new features are pushed to the main branch.


<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->

### Release strategy

The release strategy ensures a smooth deployment of the code and the infrastructure across all 3 environments (local, cloud and UAT), its main goal is maintaining high quality and minimizing any risk. Its main focus is the process of HOW code moves between the environments. This includes processes such as deployment, testing, approval and version control practices.

1. **Release Workflow Overview Development: **
1. New features or updated bug fixes are developed locally on thefeature branches. 
1. Integration Testing (Cloud Development): The changes made are merged into the development branch, this allows the automated CI/CD pipelines to run tests. 
1. User Acceptance Testing (UAT): Once integration testing is done, the code is merged into the main branch which deploys the app to the UAT environment, the users/customers validate the system in the UAT environment. 
1. Production: After approval from stakeholders, the code is moved to production


<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->

## Software Quality Assurance (SQA)
The Software Quality Assurance (SQA) process makes sure that the developed system is correlated to the defined quality standards and that it  functions as expected as well as that it meets all business requirements. The SQA process includes planning, managing, testing, and reporting on various quality aspects of the system. The SQA mainly cover code quality, functional correctness, performance and security.

**Main SQA Activities**
1. Code Review:

Peer code reviews are done and maintained for every single major feature of the system. The code is continuously examined to make sure its aligned with the standards and requirements of the business/customer. Here, tools like Flake8 are used to enforce coding standards and notice issues.

1. Automated Testing:

Automated unit, integration, and functional tests are run through GitHub Actions on every single code push and pull request. Here, pytest is used to conduct unit testing on the backend API, while Jest and Vue Test Utils are used to validate frontend functionality.
Continuous Integration (CI) makes sure that the the code is tested on each commit automatically.

1. Test Coverage Analysis:

Test coverage tools are integrated to make sure that critical parts of the application are covered by tests. 

1. Functional Testing:

Functional tests mainly focuses on ensuring that the system performs core functions like creating, retrieving, updating, and deleting accounts as expected. 

1. Performance Testing:

Performance benchmarks are done to ensure that the system meets performance expectations. Here, tools like Postman or Apache JMeter are used to simulate API load.

1. Security Audits:

Regular security audits are done to identify vulnerabilities, especially when it comes to sensitive data such as bank account information. 

### Test plan

The testing approach implemented for this system mainly focuses on the backend API, this is to make sure that the most importat functionalities are working properly and meet the user's expectations. The functionality of the APIs will be tested without diving into their internal structures instead it will focus on validating the API responses, data integrity, and error handling.

Testing techniques to be used include:

* Unit Testing: To verify that single individual functions within the API work as expected.
1. Test Account Model:
Verify that an account can be created when the user enters valid personal information (name, currency, country), it also makes sure that the optional attributes such as balance have default values.
1. Test Input Validation:
It validates that an error message is sent if a required field is left empty, or when incorrect information has been inputted by the user. 

* Functional Testing: To ensure that the main API's functionalities, such as creating, retrieving, updating, and deleting bank accounts, work as expected.
1. Test Create Account API:
Sends a POST request to /accounts with valid account data and verifies that the response status code is 201 (Created) and the account is saved in the database, otherwise (missing fields/invalid data) send a 400 (Bad Request) error.

1. Test Retrieve Account API:
Sends a GET request to /accounts/<id> to retrieve an account by the account ID and makes sure that the correct account data is returned.
The test for an invalid account ID responds with a  404 (Not Found) error.

1. Test Update Account API:
Send a PUT request to /accounts/<id> with the updated account details and responses with a 200 (OK) status code and the data is updated in the database, otherwise (invalid data) proper error handling  is done.

1. Test Delete Account API:
Send a DELETE request to /accounts/<id> in order to delete an account, if successful return a 200 (OK) status code and the account is removed from the database, otherwise, ensure a 404 (Not Found) error is returned.

* Integration Testing: To test the integration of the API with the database, making sure that interaction between the API and PostgreSQL is well.
1. Database Integration:
Verifies that the API successfully communicates with the PostgreSQL database, ensuring data is coherent across all CRUD operations.
1. API-Datastore Interaction:
Makes sure that account data is correctly stored, retrieved, and modified in the database depending on user requests.

* Error Handling Testing: To ensure that the system appropriately handles and returns errors in case of invalid inputs or system issues.
1. Invalid Data Input:
Tests API endpoints with invalid data and ensure error handling.
1. Non-existent Resources:
Verifies that requests to retrieve, update, or delete non-existent accounts return appropriate error messages (404 Not Found).

Testing tools:

Pytest: For backend unit and functional testing.
Postman or curl: For manually testing API requests and responses.
Flake8: For code linting to ensure coding standards are met.


