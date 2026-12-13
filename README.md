# VerifAI
A smart digital certificate verification platform that uses unique QR codes to generate, manage, and verify certificates instantly. Built using AWS services to prevent fake certificates, ensure authenticity, and make certificate verification simple, fast, and secure.
Real Paper – Digital Certificate Verification System
A secure, QR-based platform for issuing, managing, and verifying digital certificates.
Overview
Real Paper aims to make certificate issuance and verification easier, faster, and more reliable. Certificates can be forged or altered, and checking them manually can take time. This project provides a way for authorized organizations to issue digital certificates and for anyone with a certificate link or QR code to check its status.
Problem Statement
- Fake certificates can be created and shared.
- Genuine certificates may be altered.
- Manual verification can be slow and difficult to manage, especially for large events.
Proposed Solution
The platform allows authorized organizations, such as colleges and event organizers, to generate certificates in bulk. Each certificate receives a unique ID and QR code. When the QR code is scanned, a verification page displays the certificate's details and current status.
Key Features
- QR Code Verification: Scan a certificate's unique QR code to check its authenticity and status.
- Bulk Certificate Generation: Upload participant details and generate certificates for multiple recipients.
- Certificate Management: View and manage issued certificates.
- Status and History Tracking: Record relevant certificate actions, such as changes or withdrawal, so the verifier can see the current status.
- Access Control: Restrict certificate issuance to authorized organizations or administrators.
Intended Users
- Students and certificate recipients
- College clubs and event organizers
- Recruiters and employers
- College administration
How It Works
1. An authorized organization signs in.
2. The organization enters recipient and event details or uploads a participant list.
3. The system generates a certificate for each recipient.
4. Each certificate is assigned a unique verification ID and QR code.
5. A recipient can share or download the certificate.
6. A verifier scans the QR code or opens its verification link.
7. The verification page displays the certificate details and status, such as Valid, Invalid, or Withdrawn.
Planned AWS Services
The following AWS services are planned for the project. The final services may change as implementation progresses.
AWS Service	Intended use
AWS Lambda	Run backend functions without managing servers
Amazon S3	Store certificate files and related assets
Amazon DynamoDB	Store certificate records and metadata
AWS Key Management Service (KMS)	Manage encryption keys and protect sensitive data
Amazon API Gateway	Provide APIs between the frontend and backend
Amazon Cognito	Manage user sign-in and authentication
Amazon Simple Email Service (SES)	Send certificates or notifications by email
Amazon CloudFront	Deliver the website and static content
AWS Step Functions	Coordinate multi-step workflows
AWS CloudTrail	Record activity in the AWS account


Security and Privacy
- Only authorized users should be able to issue certificates.
- Verification pages should show only the information needed to verify a certificate.
- Sensitive data should be protected using appropriate access controls and encryption.
- Certificate status and relevant changes should be recorded so that verifiers can identify withdrawn or modified records.
Project Structure
The repository may be organized as follows:
real-paper/
├── frontend/       # Website and user interface
├── backend/        # Application and API logic
├── aws/            # AWS infrastructure and configuration
├── database/       # Database schemas, scripts, or documentation
├── certificates/   # Certificate templates and sample assets
└── README.md       # Project documentation
Update this structure to match the files and folders actually added to the repository.
Getting Started
This project is under development. Setup instructions will be added when the application structure, dependencies, and deployment process are finalized.

When contributing, check the relevant folder's documentation and avoid committing credentials, access keys, or other secrets.
Project Status
Status: In development / hackathon prototype.

Features, AWS services, and implementation details may change as the project develops.
Contributing
Contributions from team members are welcome.
1. Clone the repository.
2. Create a separate branch for your work.
3. Make and test your changes.
4. Commit your changes with a clear message.
5. Push your branch and open a pull request for review.
Please coordinate with the team before changing shared architecture, AWS resources, or database structures.
Team
Souradeep Panda-https://github.com/ProRick2358Y
Nilayan-https://github.com/NilayanSingh
Ayush-https://github.com/Alexy-ak0

License
This project is licensed under the GNU General Public License v3.0 (GPL-3.0). See the LICENSE file for the full license text.
