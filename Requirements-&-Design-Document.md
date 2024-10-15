## Introduction

### General System Description

<!-- TODO: Provide a Product Description.

- Describe why the software (or upgrade) is being developed,
- List the most important features and capabilities,
- What is the software project intended to accomplish (objectives)

This section should also summarize the decision to develop software of a particular type.
For some software types, certain sections are not applicable
 -->

An upgrade will be implemented in the in the bank account management system for IE. New features will be implemented and it will be tested and deployed in the cloud in a User Acceptance Testing Environment for appropriate testing before production. The following features will be implemented:

- A home page in the root URL of the website to welcome users
- A new `country` field for the bank accounts data so users will be able to submit a new account with a country

The software should accomplish the following:

- Create, read, update, and delete bank accounts
- Unit tests before production for error free software
- CI/CD pipeline using github actions
- Deployment on azure using azure insights to monitor application

### System Context

<!-- TODO: Describe the context where this software product will run. Does it require other software? Expected number of users? Any other context relevant for the document
 -->

The software will be deployed on Azure cloud. The infrastructure will be handled through Azure Resource Manager with their native infrasture as code (IaC) Bicep language. The CI/CD pipeline for the application will be taken care of with github actions.
There are no other additional software platforms being used but the software itself will have a decoupled backend and frontend. The frontend is written in javascript using the frontend framework Vue. The backend is written in python using the backend framework flask for the API.
The expected number of users will not exceed 10 000, which is based on the number of employees and students within the university
For storing the data of the users accounts a PostgreSQL database will be used directly on the azure platform

### Assumptions

<!-- TODO: Provide a list of assumptions that are made in the design of the software.

Assumptions are statements about future situations, beyond the control of the project,
whose outcome influence the success of a project. Identify basic assumptions upon which
the specific software requirements depend such that if the assumptions change, the
requirements also change.

Assumptions include:
- Availability of a hardware / software platform
- Developments in technology
- Availability of personnel
- Availability of specific equipment
 -->

The following are the assumptions made at the time the IE bank account management system was created:

1. The necessary hardware and software on the Azure will be available and functional throughout the project lifecycle
2. The frameworks being used will remain in a stable state throughout the project's development cycle
3. There will be at least one developer will be able to oversee the development, test, and deployment phases of the application
4. The UAT environment will be set up on time from the requirements of the IT department and mimic the production environment accurately
5. Access to the testing tools for the CI/CD pipeline in github actions will be granted
6. Dummy data or anonymised data for bank account will be available to test without violating any data privacy laws
7. Development teams will be able to adopt the github flow branch strategy

### Constraints

<!-- TODO: Provide a list of constraints that are imposed on the design of the software.

Constraints are conditions outside the control of the project that limit the design
alternatives. Describe any high level items that limit the developer's options for designing
the software such as:
- Standards (including hardware and software) Imposed on the Solution
- Schedule
- Budget
- Preferred Software Programming Language(s)
- Required Development Tools
- Handling of Security Requirements (if any)
- Potential Risks
- Policy and Regulation
 -->

#### Standards

The bank management software must use a cloud service provider to function and not any private server.

#### Schedule

The application must be completed and tested on a UAT environment by 13/10/2024.

#### Budget

The allocated budget for this project must remain under $150 a month.

#### Preferred Software Programming Languages

The fronted must adhere to javascript es5 and not commonjs. Vue version 2 must be used despite its depreciation from Vue version 3. For the backend python version 11 using the flask 3.0.0. For the infrastructure bicep must be used. Using any other programming language will not be permitted as it would create unnecessary complexion.

#### Required Development tools

- Git
- Nodejs
- Flask
- Azure CLI

#### Potential Risks

All API routes for the web application are not protected by any type of authentication. Hence, unintended users may access the platform. Furthermore, no rate limiting is applied, hence users can abuse the webapp and cause a DDOS attack.

#### Policy and Regulation

The app will be open sourced so anyone who would like to use the code may do so at their pleasure.

## Software Requirements

### Functional requirements

<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.
- Describe engineering algorithms and business rules to be used in general terms
- Describe sources of inputs (manual data entry, read files, etc.)
- Describe the range of validity of input and validation
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations
- Describe the outputs required: such as report formats, plotting, etc.
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->

1. **FR-001: View Home Page**
   - **Description**: The system must display a home page when the user accesses the root URL.
   - **Inputs**: None (browser request to root URL).
   - **Validation**: N/A.
   - **Outputs**: Home page content with navigation links.

2. **FR-002: Add Bank Account**
   - **Description**: Users must be able to create a new bank account by providing relevant details (name, currency, country).
   - **Inputs**: Manual data entry (account name, currency, country).
   - **Validation**: All fields are mandatory, country must be a valid ISO code.
   - **Outputs**: Confirmation of account creation or validation error.

3. **FR-003: Edit Bank Account Details**
   - **Description**: Users must be able to edit an existing bank account's details.
   - **Inputs**: Manual data entry (account ID, new account details).
   - **Validation**: Account must exist; country must be valid.
   - **Outputs**: Confirmation of changes or error message.

4. **FR-004: Delete Bank Account**
   - **Description**: Users must be able to delete an existing bank account.
   - **Inputs**: Account ID.
   - **Validation**: Account must exist.
   - **Outputs**: Confirmation of deletion or error message.

5. **FR-005: View Bank Account Details**
   - **Description**: The system must allow users to view the details of their bank accounts.
   - **Inputs**: Account ID.
   - **Validation**: Account must exist.
   - **Outputs**: Display of account details (name, currency, country).

6. **FR-006: Error Handling on Invalid Inputs**
   - **Description**: The system must provide descriptive error messages when users provide invalid inputs.
   - **Inputs**: Any field (account details, country code, etc.).
   - **Validation**: Input must match the required format.
   - **Outputs**: Error message explaining the issue.

7. **FR-007: Account Country Validation**
   - **Description**: The system must validate that the account country field is filled with a valid ISO 3166-1 country code.
   - **Inputs**: Country field (manual entry).
   - **Validation**: Input must be a valid ISO country code.
   - **Outputs**: Error message on invalid input.

8. **FR-008: View All Accounts**
   - **Description**: Users must be able to view a list of all created bank accounts.
   - **Inputs**: None.
   - **Validation**: N/A.
   - **Outputs**: A list of all accounts with basic details (name, country, currency).

9. **FR-009: Filter Bank Accounts**
   - **Description**: Users must be able to filter bank accounts by specific criteria such as country or currency.
   - **Inputs**: Filter criteria (country, currency).
   - **Validation**: At least one valid filter must be applied.
   - **Outputs**: A list of filtered bank accounts.

10. **FR-010: Sort Bank Accounts**
   - **Description**: Users must be able to sort the list of bank accounts by different parameters (name, country, currency).
   - **Inputs**: Sort criteria.
   - **Validation**: Sort parameter must be valid.
   - **Outputs**: A sorted list of bank accounts.

11. **FR-011: Pagination of Bank Accounts**
   - **Description**: The system must paginate the list of bank accounts if the number of accounts exceeds a certain limit.
   - **Inputs**: Page number.
   - **Validation**: N/A.
   - **Outputs**: A paginated list of bank accounts.

12. **FR-012: Account Search**
   - **Description**: Users must be able to search for a specific bank account by name.
   - **Inputs**: Search query.
   - **Validation**: Search query must be a string.
   - **Outputs**: List of matching accounts.

13. **FR-013: Account Creation Confirmation**
   - **Description**: The system must provide a confirmation message after successfully creating a new account.
   - **Inputs**: Account details.
   - **Validation**: Account must be created successfully.
   - **Outputs**: A confirmation message.

14. **FR-014: Account Deletion Confirmation**
   - **Description**: The system must display a confirmation message when an account is successfully deleted.
   - **Inputs**: Account ID.
   - **Validation**: Account must exist and be deleted successfully.
   - **Outputs**: Confirmation of deletion.

15. **FR-015: System Notifications for Invalid Operations**
   - **Description**: The system must notify users if they attempt to perform an invalid operation (e.g., deleting a non-existent account).
   - **Inputs**: Invalid operation attempt (e.g., invalid account ID).
   - **Validation**: Operation must fail for a valid reason.
   - **Outputs**: Error notification.

16. **FR-016: Responsive User Interface**
   - **Description**: The system must provide a responsive user interface that adapts to different screen sizes (e.g., desktop, tablet, mobile).
   - **Inputs**: N/A.
   - **Validation**: User interface must adapt based on screen size.
   - **Outputs**: Consistent and user-friendly UI across devices.

17. **FR-017: Secure Data Handling**
   - **Description**: The system must handle all account data securely, ensuring it is encrypted during transfer.
   - **Inputs**: Account data.
   - **Validation**: Data must be transferred using SSL/TLS.
   - **Outputs**: Securely transmitted data.

18. **FR-018: Data Validation on Account Fields**
   - **Description**: The system must validate all user input when creating or editing accounts to ensure data integrity.
   - **Inputs**: Account details.
   - **Validation**: All fields must meet the required format (e.g., valid currency, valid name length).
   - **Outputs**: Confirmation of valid input or error message.

19. **FR-019: Edit Bank Account Confirmation**
   - **Description**: The system must display a confirmation message after successfully editing a bank account.
   - **Inputs**: Account ID, new account details.
   - **Validation**: The account must be updated successfully.
   - **Outputs**: A confirmation message.

20. **FR-020: Empty State Display for No Accounts**
   - **Description**: The system must display an empty state message when no bank accounts are present in the system.
   - **Inputs**: N/A.
   - **Validation**: N/A.
   - **Outputs**: An empty state message (e.g., "No accounts available").

| **Requirement ID** | **Description**                                             | **Inputs**                       | **Validation**                                 | **Outputs**                                  |
|-------------------|-------------------------------------------------------------|----------------------------------|------------------------------------------------|----------------------------------------------|
| **FR-001**        | View Home Page                                               | None                             | N/A                                            | Home page content with navigation links      |
| **FR-002**        | Add Bank Account                                             | Account name, currency, country  | All fields are mandatory, valid ISO country    | Confirmation of account creation or error    |
| **FR-003**        | Edit Bank Account Details                                    | Account ID, new account details  | Account must exist, valid country              | Confirmation of changes or error message     |
| **FR-004**        | Delete Bank Account                                          | Account ID                       | Account must exist                            | Confirmation of deletion or error message    |
| **FR-005**        | View Bank Account Details                                    | Account ID                       | Account must exist                            | Display of account details                   |
| **FR-006**        | Error Handling on Invalid Inputs                             | Any field (e.g., account details)| Input must match the required format           | Error message explaining the issue           |
| **FR-007**        | Account Country Validation                                   | Country field (manual entry)     | Valid ISO country code                        | Error message on invalid input               |
| **FR-008**        | View All Accounts                                            | None                             | N/A                                            | List of all accounts with basic details      |
| **FR-009**        | Filter Bank Accounts                                         | Filter criteria (country, currency) | At least one valid filter must be applied      | List of filtered bank accounts               |
| **FR-010**        | Sort Bank Accounts                                           | Sort criteria                    | Sort parameter must be valid                  | Sorted list of bank accounts                 |
| **FR-011**        | Pagination of Bank Accounts                                  | Page number                      | N/A                                            | Paginated list of bank accounts              |
| **FR-012**        | Account Search                                               | Search query                     | Search query must be a string                 | List of matching accounts                    |
| **FR-013**        | Account Creation Confirmation                                | Account details                  | Account must be created successfully          | Confirmation message                         |
| **FR-014**        | Account Deletion Confirmation                                | Account ID                       | Account must be deleted successfully          | Confirmation of deletion                     |
| **FR-015**        | System Notifications for Invalid Operations                  | Invalid operation attempt        | Operation must fail for a valid reason        | Error notification                           |
| **FR-016**        | Responsive User Interface                                    | N/A                              | User interface must adapt based on screen size | Consistent UI across devices                 |
| **FR-017**        | Secure Data Handling                                         | Account data                     | Data must be transferred using SSL/TLS        | Securely transmitted data                    |
| **FR-018**        | Data Validation on Account Fields                            | Account details                  | All fields must meet the required format      | Confirmation of valid input or error message |
| **FR-019**        | Edit Bank Account Confirmation                               | Account ID, new account details  | Account must be updated successfully          | Confirmation message                         |
| **FR-020**        | Empty State Display for No Accounts                          | N/A                              | N/A                                            | Empty state message (e.g., "No accounts available") |

### Non-functional requirements

#### Security

<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

1. **NFR-001: Authentication and Authorization**

   - **Description**: The system must enforce secure authentication and authorization mechanisms for Azure App Service and Azure Database for PostgreSQL across all environments.
   - **Security Controls**:
     - **Development Environment**: Azure Active Directory (Azure AD) must be used for user authentication. Developers and admins should authenticate using Multi-Factor Authentication (MFA).
     - **Testing/UAT Environment**: Role-based access control (RBAC) in Azure AD must be implemented to restrict access to the UAT environment. Only authorized users should access the UAT database.
     - **Production Environment**: Azure AD with MFA must be enforced for all production access. Use RBAC to ensure that only authorized personnel can access sensitive resources such as the database and application services.

2. **NFR-002: Data Encryption**

   - **Description**: Sensitive data in the Azure App Service and Azure Database for PostgreSQL must be encrypted both at rest and in transit across all environments.
   - **Security Controls**:
     - **Development Environment**: TLS must be enabled for encrypting data in transit between the app and the PostgreSQL database. Development environments must use Azure's disk encryption for data storage.
     - **Testing/UAT Environment**: Data must be encrypted in transit using TLS for database connections. Transparent Data Encryption (TDE) must be applied to the Azure Database for PostgreSQL to protect data at rest.
     - **Production Environment**: TLS encryption must be enforced for all communications between the Azure App Service and Azure Database for PostgreSQL. TDE must be used to protect sensitive data stored in the production database.

3. **NFR-003: Audit Logging and Monitoring**

   - **Description**: The system must implement detailed audit logging and monitoring of security-related events in Azure App Service and Azure Database for PostgreSQL.
   - **Security Controls**:
     - **Development Environment**: Use Azure Monitor and Application Insights to track development activities, including failed access attempts and other key events. Configure logging for database query activity.
     - **Testing/UAT Environment**: Enable diagnostic logging for Azure App Service and PostgreSQL, capturing security events such as unauthorized access attempts or performance issues. Logs must be reviewed regularly.
     - **Production Environment**: Detailed audit logs must be configured for both Azure App Service and PostgreSQL. Logs should capture critical activities like database access, authentication attempts, and data modifications. Logs must be securely stored and retained as per compliance requirements.

4. **NFR-004: System Patching and Vulnerability Management**

   - **Description**: Azure App Service and Azure Database for PostgreSQL must be regularly patched, and vulnerabilities must be managed across all environments.
   - **Security Controls**:
     - **Development Environment**: Ensure development code dependencies are regularly scanned for vulnerabilities using tools like Azure Defender for App Service. Microsoft-managed services like Azure App Service should automatically receive patches.
     - **Testing/UAT Environment**: Apply security patches to UAT environments as soon as updates are available. Vulnerability assessments should be performed regularly to ensure the UAT environment remains secure.
     - **Production Environment**: Both Azure App Service and PostgreSQL must be patched to the latest versions with automated patching enabled. Regular vulnerability scans should be scheduled, and any identified issues must be resolved immediately to avoid potential breaches.

5. **NFR-005: Data Access and Privacy Controls**
   - **Description**: The system must ensure strict access control policies for Azure App Service and Azure Database for PostgreSQL, with a focus on data privacy.
   - **Security Controls**:
     - **Development Environment**: Developers must not have access to sensitive customer data. Use synthetic or anonymized data for development purposes. Access to the Azure Database must be restricted to only necessary personnel.
     - **Testing/UAT Environment**: Use anonymized or masked data in the UAT environment to comply with data privacy regulations (GDPR, CCPA). Ensure that access to UAT data is controlled through RBAC.
     - **Production Environment**: Implement fine-grained access controls to ensure only authorized personnel can access sensitive customer data in the production database. Apply the principle of least privilege, limiting data access to only necessary roles.

#### Availability and reliability

<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

1. **NFR-001: High Availability Configuration**

   - **Description**: The system must be available 99.95% of the time in production, ensuring minimal downtime for users.
   - **Availability Controls**:
     - **Azure App Service**: Must be deployed in a high-availability configuration with automatic scaling and use of multiple **Availability Zones**.
     - **Azure Database for PostgreSQL**: Configure the **Flexible Server** with automatic failover across Availability Zones.
   - **Acceptable Maintenance Window**: Maintenance activities must be scheduled during non-peak hours (e.g., 2 AM - 5 AM).

2. **NFR-002: Zero-Downtime Deployment**

   - **Description**: The system must support zero-downtime deployments, ensuring that new releases do not interrupt availability.
   - **Availability Controls**:
     - **Azure App Service**: Implement **blue-green** or **canary deployment** strategies to roll out updates with no downtime.
     - **Azure Database for PostgreSQL**: Apply **online migrations** for database changes to avoid service interruptions.
   - **Acceptable Maintenance Window**: Regular deployments should occur outside of business hours, with a zero-downtime approach.

3. **NFR-003: Fault Tolerance and Failover**

   - **Description**: The system must tolerate hardware failures and automatically fail over to backup instances or regions.
   - **Reliability Controls**:
     - **Azure App Service**: Utilize **Availability Zones** for failover. The app should automatically failover to a backup zone in case of failure.
     - **Azure Database for PostgreSQL**: Configure **automatic failover** within the same or across regions to maintain reliability.
   - **Reliability Metric**: Achieve 99.95% reliability with automatic failover mechanisms.

4. **NFR-004: Data Integrity and Consistency**

   - **Description**: The system must ensure data consistency and integrity during high loads and system failures.
   - **Reliability Controls**:
     - **Azure App Service**: Ensure **database transaction logging** and rollback mechanisms for safe data operations.
     - **Azure Database for PostgreSQL**: Implement **ACID-compliant transactions** for consistent data handling.
   - **Reliability Metric**: Guarantee 99.9% of all data operations are completed without data loss or inconsistency.

5. **NFR-005: Backup and Disaster Recovery**
   - **Description**: The system must have robust backup and disaster recovery processes in place to ensure availability in the event of regional failures.
   - **Availability Controls**:
     - **Azure App Service**: Set up automated backups and failover strategies with **Azure Traffic Manager** for cross-region traffic rerouting.
     - **Azure Database for PostgreSQL**: Schedule automatic daily backups and enable **point-in-time recovery**.
   - **Acceptable Maintenance Window**: Backup operations must be scheduled during non-peak hours and must not affect production performance.

#### Recoverability

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

1. **NFR-001: Recovery Time Objective (RTO)**

   - **Description**: The system must be recoverable within a maximum of **1 hour** after a failure or disaster to minimize downtime.
   - **Recoverability Controls**:
     - **Azure App Service**: Use automated scaling and **Azure Traffic Manager** to redirect traffic to an available region within 1 hour.
     - **Azure Database for PostgreSQL**: Enable **automatic failover** and replication across Availability Zones to minimize downtime and quickly restore database services.
   - **RTO Metric**: Recovery of all critical services must occur within 1 hour of an incident.

2. **NFR-002: Recovery Point Objective (RPO)**

   - **Description**: The system must ensure that no more than **5 minutes of data** is lost during a failure, ensuring minimal data loss after recovery.
   - **Recoverability Controls**:
     - **Azure App Service**: Integrate continuous backups of the application state and configuration. Use **Azure Backup** to ensure data retention.
     - **Azure Database for PostgreSQL**: Implement **point-in-time recovery (PITR)** to recover to a specific timestamp, ensuring that the system can roll back to within 5 minutes of the last data write.
   - **RPO Metric**: The system must be capable of recovering with no more than 5 minutes of data loss.

3. **NFR-003: Backup Frequency and Retention**

   - **Description**: The system must create and store backups of critical application and database data every **15 minutes** to minimize data loss in the event of a failure.
   - **Recoverability Controls**:
     - **Azure App Service**: Schedule **automatic backups** of application settings and configurations every 15 minutes. Ensure backups are replicated across regions.
     - **Azure Database for PostgreSQL**: Set up **continuous backup** and storage of database snapshots every 15 minutes, with at least a 30-day retention policy for backups.
   - **Backup Metric**: Backup frequency must ensure 15-minute intervals between backups with at least 30 days of retention.

4. **NFR-004: Automated Failover and Redundancy**

   - **Description**: The system must automatically fail over to a secondary region or instance in case of a failure, with minimal manual intervention required.
   - **Recoverability Controls**:
     - **Azure App Service**: Enable **automatic failover** by using redundant instances in multiple regions through **Azure Traffic Manager** or **Azure Front Door**.
     - **Azure Database for PostgreSQL**: Configure **geo-replication** to replicate data across multiple regions, ensuring automatic failover to a secondary region in case of regional failure.
   - **Failover Metric**: The system must automatically fail over within 5 minutes, without manual intervention, during a disaster or major failure.

5. **NFR-005: Disaster Recovery Testing**
   - **Description**: The system must undergo regular **disaster recovery (DR) drills** every **6 months** to validate the effectiveness of the recovery processes.
   - **Recoverability Controls**:
     - **Azure App Service**: Perform disaster recovery simulations every 6 months, ensuring that the app can be restored to a backup region or instance as per defined RTO and RPO targets.
     - **Azure Database for PostgreSQL**: Conduct regular testing of **geo-replication** and **point-in-time recovery** mechanisms to ensure database recoverability.
   - **DR Testing Metric**: Successful recovery to meet RTO and RPO targets must be validated through biannual disaster recovery testing.

#### Business Continuity

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

1. **NFR-001: Essential Service Continuity**

   - **Description**: The system must ensure that critical business functions, such as access to customer accounts and transaction processing, remain operational during a disaster.
   - **Business Continuity Controls**:
     - **Azure App Service**: Ensure that essential services, including the web interface for customers and administrative users, are highly available and hosted across multiple regions.
     - **Azure Database for PostgreSQL**: Configure the database to automatically switch to a backup region or instance to ensure continuous access to account and transaction data.
   - **Continuity Metric**: Critical services must remain operational with no more than 5 minutes of downtime during a disaster.

2. **NFR-002: Communication and Collaboration Tools Availability**

   - **Description**: The system must maintain the availability of internal communication tools (e.g., email, messaging platforms) during a disaster to ensure smooth coordination among teams.
   - **Business Continuity Controls**:
     - **Azure Communication Services**: Use Azure-hosted communication tools for internal team coordination during disruptions. These tools must be resilient and available even if a primary region is affected.
     - **Backup Communication Platforms**: Maintain alternative communication platforms that are geographically distributed.
   - **Continuity Metric**: Communication tools must remain available with no more than 2 minutes of downtime to ensure team coordination during a disaster.

3. **NFR-003: Remote Access to Critical Systems**

   - **Description**: The system must ensure that employees can securely access critical business systems from remote locations if physical office access is disrupted due to a disaster.
   - **Business Continuity Controls**:
     - **Azure App Service**: Ensure remote access to the web application for employees using secure VPNs or role-based access controls (RBAC).
     - **Azure Active Directory (AD)**: Leverage Azure AD for secure, role-based remote access to cloud resources, enabling employees to continue their functions remotely.
   - **Continuity Metric**: Employees must be able to securely access critical systems remotely with minimal setup and within 15 minutes of a disaster event.

4. **NFR-004: Data Availability and Integrity**

   - **Description**: The system must ensure that critical business data remains available and uncorrupted during and after a disaster, with no data loss beyond predefined recovery points.
   - **Business Continuity Controls**:
     - **Azure Database for PostgreSQL**: Implement **geo-replication** and regular backups to ensure data remains accessible in multiple locations.
     - **Azure Storage**: Store essential documents and business data in **geo-redundant storage (GRS)**, ensuring that data remains available in the event of a regional disaster.
   - **Continuity Metric**: Ensure zero data corruption and no more than 5 minutes of data loss (RPO) during a disaster.

5. **NFR-005: Incident Response and Recovery Planning**
   - **Description**: The organization must have a detailed incident response and recovery plan that can be executed immediately during a disaster to minimize downtime and business impact.
   - **Business Continuity Controls**:
     - **Business Continuity Management Program (BCMP)**: Implement and maintain an Azure-based Business Continuity Management Program (BCMP) that outlines the steps for incident response and recovery.
     - **Incident Response Teams**: Designate and train response teams to execute the recovery plan during a disaster, ensuring minimal disruption to business operations.
   - **Continuity Metric**: Incident response teams must initiate recovery procedures within 10 minutes of detecting a disaster, with full execution of the continuity plan within 1 hour.

#### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

1. **NFR-001: Resource Auto-Scaling and Cost Optimization**

   - **Description**: The system must automatically scale resources up or down based on demand to avoid over-provisioning and reduce costs.
   - **Cost Management Controls**:
     - **Azure App Service**: Enable **auto-scaling** based on real-time traffic and resource usage (e.g., CPU, memory) to ensure only the required number of instances are running.
     - **Azure Database for PostgreSQL**: Implement **auto-scaling** for database resources, such as storage and compute, to scale according to demand and avoid under-utilization of resources.
   - **Cost Metric**: Minimize unnecessary resource consumption, targeting a cost reduction of 20% through auto-scaling optimization.

2. **NFR-002: Cost Monitoring and Alerts**

   - **Description**: The system must continuously monitor resource consumption and provide real-time cost alerts when spending exceeds predefined thresholds.
   - **Cost Management Controls**:
     - **Azure Cost Management and Billing**: Set up real-time cost monitoring using Azure's built-in cost management tools. Configure alerts to notify the finance or operations team when costs exceed budget thresholds.
     - **Budget Planning**: Implement monthly and quarterly budget limits for services such as App Service and PostgreSQL.
   - **Cost Metric**: Generate cost alerts when expenses exceed 80% of the allocated monthly budget, preventing unexpected overruns.

3. **NFR-003: Reserved Instance Utilization**

   - **Description**: The system must leverage **reserved instances** for predictable workloads to minimize long-term cloud expenses.
   - **Cost Management Controls**:
     - **Azure App Service**: Utilize reserved instance pricing for services with predictable usage patterns, reducing hourly costs.
     - **Azure Database for PostgreSQL**: Purchase reserved compute and storage resources for long-term database workloads to lower costs compared to pay-as-you-go pricing.
   - **Cost Metric**: Achieve a cost reduction of 30% by shifting predictable workloads to reserved instance plans.

4. **NFR-004: Optimize Storage and Data Retention Policies**

   - **Description**: The system must optimize storage costs by implementing efficient data retention and archival strategies.
   - **Cost Management Controls**:
     - **Azure Blob Storage**: Move infrequently accessed data to **cool** or **archive** storage tiers to reduce costs while retaining data for compliance.
     - **Azure Database for PostgreSQL**: Implement **automatic data archiving** for old or unused data, minimizing the storage footprint and related costs.
   - **Cost Metric**: Reduce storage costs by 25% through optimized data retention policies and use of lower-cost storage tiers.

5. **NFR-005: Cost Reporting and Forecasting**
   - **Description**: The system must provide detailed monthly and quarterly cost reports to forecast future expenses and adjust spending as needed.
   - **Cost Management Controls**:
     - **Azure Cost Management**: Generate detailed reports that break down costs by service (e.g., App Service, PostgreSQL) and usage. Use **forecasting tools** to predict future costs based on historical usage.
     - **Cost Analysis**: Analyze trends and implement strategies (e.g., reserved instances, auto-scaling) to optimize costs moving forward.
   - **Cost Metric**: Forecast future expenses with an accuracy of 95%, enabling proactive budget adjustments and cost optimizations.

#### System maintenance and support

<!-- TODO: describe 5 non functional requirements for system maintenance and support, which is the process of maintaining and supporting the system for end users in production. System maintenance and support aims to minimize the time and effort required to maintain and support the system.

Reference links:
- Azure Monitor overview: https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- Azure Application Insights overview: https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview
- Overview of Log Analytics in Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- Apply design principles and advanced operations: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/design-principles
- Workload operations in cloud management: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/workload
-->

1. **NFR-001: Automated Monitoring and Alerting**

   - **Description**: The system must provide automated, real-time monitoring of performance, health, and availability, with alerts for any anomalies or failures.
   - **Maintenance and Support Controls**:
     - **Azure Monitor**: Utilize Azure Monitor to track key performance indicators (KPIs) like CPU usage, memory, and response times.
     - **Azure Application Insights**: Enable Application Insights for real-time performance monitoring, user behavior tracking, and error detection.
     - **Automated Alerts**: Configure automated alerts for critical issues (e.g., server downtime, database errors) that notify the support team immediately.
   - **Maintenance Metric**: All critical system issues must trigger alerts within 2 minutes of detection, minimizing downtime.

2. **NFR-002: Self-Healing Mechanisms**

   - **Description**: The system must incorporate self-healing mechanisms to automatically recover from minor failures without requiring manual intervention.
   - **Maintenance and Support Controls**:
     - **Azure App Service**: Implement auto-restart for services that fail unexpectedly, allowing the system to recover without manual input.
     - **Azure Database for PostgreSQL**: Configure automatic failover and resource scaling to manage system overloads or minor failures.
     - **Auto-Healing**: Set up self-healing scripts that restart failing components or scale resources as needed.
   - **Maintenance Metric**: At least 95% of minor issues should be resolved automatically without human intervention.

3. **NFR-003: Centralized Log Management**

   - **Description**: The system must provide centralized logging to simplify error tracking and troubleshooting across all services.
   - **Maintenance and Support Controls**:
     - **Azure Log Analytics**: Use Azure Log Analytics to collect and centralize logs from various system components, including the web application and database.
     - **Error Tracking**: Implement consolidated dashboards for real-time access to logs, providing support teams with immediate insights into system behavior.
     - **Log Retention**: Ensure logs are retained for a minimum of 30 days to allow for historical troubleshooting.
   - **Maintenance Metric**: Centralized logs should be available in near real-time, with logs retained for at least 30 days for troubleshooting.

4. **NFR-004: Scheduled Maintenance Windows**

   - **Description**: The system must have designated maintenance windows for updates and patches that minimize user disruption.
   - **Maintenance and Support Controls**:
     - **Azure App Service and PostgreSQL**: Schedule regular updates, patching, and backups during non-peak hours (e.g., weekends, early mornings) to avoid impacting users.
     - **Maintenance Notifications**: Notify end users at least 24 hours before any scheduled maintenance that could impact availability.
   - **Maintenance Metric**: All scheduled maintenance must occur within predefined windows, with a maximum of 2 hours of downtime per maintenance window.

5. **NFR-005: Tiered Support and Documentation**
   - **Description**: The system must provide multi-tiered support for end users, along with up-to-date, easily accessible documentation for troubleshooting common issues.
   - **Maintenance and Support Controls**:
     - **Tiered Support**: Implement a tiered support structure (e.g., Level 1 for basic issues, Level 2 for advanced technical support).
     - **Documentation**: Maintain comprehensive and up-to-date documentation on common troubleshooting steps, FAQs, and guides for both support teams and end users.
     - **Support Response Time**: Tiered support must guarantee a response time of 15 minutes for critical issues and 1 hour for non-critical issues.
   - **Maintenance Metric**: Achieve a first-contact resolution rate of at least 90% for Level 1 support requests and a response time of under 15 minutes for critical incidents.

## Software modelling

### Use Case and Sequential model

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

| **Use Case Name**     | Register User                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Create Bank Account                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Add Transaction                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Summary**           | Users must register with a unique username and password to access personalized features like account management and transactions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Users create a bank account by providing necessary details, including the newly required "country" field.                                                                                                                                                                                                                                                                                                                                                                                                                                       | Users can add transactions (e.g., deposits or withdrawals) to their bank accounts by providing the transaction type and amount.                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Basic Flow**        | <ol><li>The use case starts when a user selects "Register" from the home page.</li><li>The system prompts the user for a username, password, and email.</li><li>The user enters the details.</li><li>The system checks if the username already exists.</li><li>If the username is unique, the system prompts for additional information: name, phone number, and country.</li><li>The user enters the information, and the system validates required fields.</li><li>The system stores the user information and creates an account.</li><li>The system displays a success message and starts a session for the user.</li></ol> | <ol><li>The use case starts when a registered user selects "Create Account."</li><li>The system prompts the user for account name, account type, country, and initial deposit.</li><li>The user enters the details.</li><li>The system validates that all fields are correctly filled and that the initial deposit meets minimum requirements.</li><li>The system stores the account information and links it to the user.</li><li>The system displays a success message and shows the newly created account in the user's dashboard.</li></ol> | <ol><li>The use case starts when a user selects a bank account and chooses "Add Transaction."</li><li>The system prompts the user to enter the transaction type (deposit or withdrawal) and amount.</li><li>The user enters the transaction details.</li><li>The system checks that the amount is valid and that the user has sufficient balance for withdrawals.</li><li>If valid, the system updates the account balance and records the transaction.</li><li>The system displays a success message and shows the updated balance.</li></ol> |
| **Alternative Flows** | <ul><li>If the username already exists (Step 4), the system displays an error message and prompts the user to enter a new username.</li><li>If required fields are missing (Step 6), the system prompts the user to provide all necessary information before proceeding.</li></ul>                                                                                                                                                                                                                                                                                                                                             | <ul><li>If required fields are missing, the system prompts the user to provide all necessary information before proceeding.</li><li>If the initial deposit does not meet the minimum, the system displays an error message and prompts for a valid amount.</li></ul>                                                                                                                                                                                                                                                                            | <ul><li>If the transaction amount is invalid (e.g., negative or non-numeric), the system prompts the user to enter a valid amount.</li><li>If the withdrawal amount exceeds the account balance, the system displays an error message and cancels the transaction.</li></ul>                                                                                                                                                                                                                                                                   |
| **Extension Points**  | N/A                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Account validation rules can be extended.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Transaction validation logic can be extended.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Preconditions**     | The user must not be already registered.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | The user must be logged in.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | The user must be logged in and must have a valid bank account.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Postconditions**    | The user account is created, and the user is logged in.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | A new bank account is created and visible in the user's dashboard.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | The transaction is added to the account, and the account balance is updated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Business Rules**    | <ul><li>Usernames must be unique.</li><li>Email addresses must be valid.</li><li>Passwords must meet complexity requirements.</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | <ul><li>All fields are required.</li><li>The country must be a valid ISO code.</li><li>The initial deposit must meet the bank's minimum threshold.</li></ul>                                                                                                                                                                                                                                                                                                                                                                                    | <ul><li>Transaction amounts must be positive numbers.</li><li>Withdrawals must not exceed the available balance.</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                     |

---

### Explanation of Each Use Case:

1. **Register User**: This use case allows users to create a new account by providing personal information. The system ensures that the username is unique and all required fields are filled before creating the account. If successful, the user is automatically logged in.
2. **Create Bank Account**: After registering, users can create a new bank account. They must provide account details, including the newly required "country" field. The system validates the input and creates the account, linking it to the user.
3. **Add Transaction**: This use case allows users to add transactions (deposits or withdrawals) to their bank accounts. The system validates the transaction amount, ensures sufficient funds for withdrawals, and updates the account balance accordingly.

### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

![Data model design](https://github.com/restartdk/ie-bank/wiki/images/devops-data.png)

### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

![Data flow design](https://github.com/restartdk/ie-bank/wiki/images/devops-flow.png)

## Design

### Infrastructure Architecture design

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

![Infrastructure architecture design](https://github.com/restartdk/ie-bank/wiki/images/devops-arc.png)

### GUI mockups

<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->

### Environments design

<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->

#### Local development environment

Local development environment is where developers will work individually on their own machines to build and test new features before merging it to the development branch and deploying it to a cloud development environment. It allows developers to quickly iterate on code, experiment with changes without affecting any deployment issues, and test features in isolation.

#### Cloud development environment

Cloud based development environment mimics the production environment more closely where developers can run more comprehensive tests before officially putting it on in production. It also allows collaborating on large-scale changes.

#### User acceptance testing (UAT) environment

UAT environment is where stakeholders will validate the system meets their requirements before releasing into production. It serves as a test from the end-user's perspective for functionality and performance.

### Release strategy

<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->

To deploy my code and infrastructure using GitHub Actions to Azure Web App, I've designed a structured release strategy that incorporates continuous integration (CI) and continuous delivery (CD). My strategy ensures that each environment (local, cloud development, and UAT) receives properly tested and validated code, and that infrastructure is consistently provisioned using Bicep files.

#### **GitHub Actions Pipeline Design**

- **Continuous Integration (CI)**:

  - On every push to a feature branch, a GitHub Actions workflow is triggered that:
    1.  **Runs Unit Tests**: Runs tests for backend (Flask).
    2.  **Lints the Code**: Lints Vue and Flask code.
    3.  **Builds Artifacts**: Builds the Vue application, creates Docker images for Flask, and verifies the Bicep templates.
    4.  **Build Triggers**: If tests pass and linting is successful, the developer can submit a pull request for code review.

- **Continuous Delivery (CD)**:

  - **Cloud Development Deployment**:
    - When code is merged into the `development` branch:
      1.  **Azure Infrastructure Deployment**: GitHub Actions runs a workflow to deploy/update the infrastructure using Bicep templates. This includes setting up or modifying resources like the Azure Web App, PostgreSQL, and any networking configurations.
      2.  **Vue Frontend Deployment**: The Vue app is built and deployed to Azure Web App.
      3.  **Flask Backend Deployment**: The Flask app is containerized using Docker and deployed to Azure Web App with environment configurations (e.g., connection strings for the database).
      4.  **Integration Tests**: Integration tests are run against the deployed development environment.
  - **UAT Environment Deployment**:
    - When the development code is stable and tested, a pull request from `development` to `uat` triggers a deployment to the UAT environment.
      1.  **Same Workflow as Development**: The same workflow used in the cloud development environment applies here, ensuring consistency in infrastructure, code, and configurations.
      2.  **Smoke Tests**: Additional smoke tests are run to verify basic functionality in the UAT environment.

#### **Infrastructure as Code (IaC) with Bicep**

- **Infrastructure Templates**:

  - **Bicep Templates**: All Azure resources (Web App, PostgreSQL, etc.) are provisioned using Bicep templates, which are versioned alongside the application code.
  - **GitHub Actions Integration**: A specific step in the GitHub Actions workflow ensures that every deployment includes the latest infrastructure changes:
    1.  **Resource Group Creation** (if not already existing).
    2.  **Deploy Web App**: Set up or update the Azure Web App for both frontend (Vue) and backend (Flask).
    3.  **Database Setup**: Provision or update Azure Database for PostgreSQL.
    4.  **Networking**: Ensure proper networking, firewall, and security rules are applied.

- **Automated Rollbacks**: In the event of a failure during infrastructure deployment, the GitHub Actions workflow will automatically roll back to the last known good state using Bicep’s incremental deployment feature.

#### **Release to Production**

- **Final Deployment**:
  - Once the application passes UAT, a final pull request is created from the `uat` branch to `main`. Approval of this pull request triggers the production deployment.
  - **Production Deployment Workflow**:
    1.  **Same Workflow as UAT**: The same infrastructure and application deployment workflows are applied to ensure consistency.
    2.  **Azure Application Insights**: Application monitoring is enabled, providing real-time metrics and logs for the production environment.

#### **Monitoring and Rollbacks**

- **Azure Application Insights**: This is used for real-time monitoring of both UAT and production environments. It captures:
  - Application performance metrics (e.g., response times, error rates).
  - Logs for debugging.
  - Custom alerts for key metrics (e.g., downtime, high response time).
- **Rollback Strategy**:
  - **Automatic Rollback on Failure**: If a deployment fails in production, GitHub Actions can automatically roll back to the previous stable release.
  - **Manual Rollback**: In case of critical issues detected post-release, the team can trigger a manual rollback by redeploying the previous version.

#### Elements Required for Each Environment:

- **Local Development**:
  - Docker or virtual environments for Flask and Vue.
  - Mock databases or local PostgreSQL.
  - Bicep validation tools to test infrastructure code.
- **Cloud Development**:

  - Azure Web App and PostgreSQL Database.
  - GitHub Actions to handle deployment and testing.
  - Azure App Service for hosting Vue (frontend) and Flask (backend).

- **UAT**:
  - Azure Web App and PostgreSQL (similar to production).
  - Full integration with Azure Application Insights.
  - Full CI/CD pipeline integration for automated testing and deployment.

## Software Quality Assurance (SQA)

### Test plan

<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been planned for the product.

Given the limited time and resources available for testing in this assignment, limit the scope to the tests to be performed on the backend API
-->

The API will be tested using unit and functional tests.

1. **Unit Tests**:

   - Unit tests focus on the smallest parts of the application—individual functions or methods. They ensure that models and business logic behave as expected.
   - The key entities to test include:
     - Bank account creation logic.
     - Validity of account fields like name, currency, account number, balance, and status.

2. **Functional Tests**:

   - Functional tests cover the broader functionality of the system by testing the entire application stack, including routing and HTTP request handling.
   - Key functionalities such as fetching bank accounts, creating accounts, and handling incorrect routes will be tested.

3. **Testing Tools**:
   - **Pytest**: Used for writing both unit and functional tests.
   - **Flask’s Test Client**: Used for simulating HTTP requests to test the API routes.

---

#### **Tests to be Performed**

##### **Unit Tests**:

1. **`test_create_account`**:
   - **Purpose**: Ensures that when a new bank account is created, all attributes (e.g., `name`, `currency`, `account_number`, `balance`, `status`, `country`) are assigned and initialized correctly.
   - **Test Plan**:
     - Create an `Account` object.
     - Verify that the name and currency match the input.
     - Ensure that an account number is generated.
     - Ensure that the balance is initialized to 0.0.
     - Verify the account status is set to "Active."

##### **Functional Tests**:

1. **`test_get_accounts`**:

   - **Purpose**: Ensures the `/accounts` route returns the correct response when accessed via a GET request.
   - **Test Plan**:
     - Make a GET request to `/accounts`.
     - Check that the response status code is 200 (OK).

2. **`test_dummy_wrong_path`**:

   - **Purpose**: Ensures that accessing an invalid route returns the correct error response.
   - **Test Plan**:
     - Make a GET request to a non-existent route (e.g., `/wrong_path`).
     - Check that the response status code is 404 (Not Found).

3. **`test_create_account`**:
   - **Purpose**: Ensures that an account can be created via a POST request.
   - **Test Plan**:
     - Make a POST request to `/accounts` with dummy data (name, currency).
     - Check that the response status code is 200 (OK) and that the account is created.
