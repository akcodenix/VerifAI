# VerifAI
A smart digital certificate verification platform that uses unique QR codes to generate, manage, and verify certificates instantly. Built using AWS services to prevent fake certificates, ensure authenticity, and make certificate verification simple, fast, and secure.
Real Paper – Digital Certificate Verification
A simple and secure way to issue, manage, and verify digital certificates using unique QR codes.
Features
- QR Code Verification: Every certificate gets a unique QR code. Scan it to open a verification page and check whether the certificate is genuine.
- Bulk Certificate Generation: Organizers can upload a list of participants and generate certificates for everyone at once.
- Certificate Status: Check whether a certificate is valid, invalid, or withdrawn.
- Certificate History: Keep a record of important certificate actions, such as updates or withdrawal.
- Admin Access: Only authorized organizations and administrators can issue certificates.
- Privacy Protection: Show only the information needed to verify a certificate.
How It Works
1. An authorized college, club, or event organizer signs in.
2. The organizer enters participant details or uploads a list.
3. The platform generates a certificate for each participant.
4. Each certificate receives a unique ID and QR code.
5. The recipient downloads or shares the certificate.
6. Anyone can scan the QR code to open its verification page.
7. The page displays the certificate details and its current status.
AWS Services
The project is planned to use the following AWS services:
Service	Purpose
AWS Lambda	Runs backend code and application functions.
Amazon S3	Stores certificate files and related assets.
Amazon DynamoDB	Stores certificate records and details.
AWS KMS	Helps protect data using encryption keys.
Amazon API Gateway	Connects the frontend with backend services.
Amazon Cognito	Handles user sign-in and authentication.
Amazon SES	Sends certificates and notifications by email.
Amazon CloudFront	Delivers website content efficiently.
AWS Step Functions	Coordinates multi-step workflows.
AWS CloudTrail	Records activity in the AWS account.


Installation
This project is currently being developed. Setup instructions will be added once the application code and deployment process are ready.
Prerequisites
- A GitHub account
- An AWS account
- Git installed on your computer
- The tools and dependencies listed by the project once development is complete
Clone the Repository
git clone <repository-url>
cd <repository-folder>
Replace <repository-url> and <repository-folder> with your repository details.
Usage
Once the application is available:
1. Sign in using an authorized account.
2. Add certificate and participant details.
3. Generate and issue the certificates.
4. Scan a certificate's QR code to verify it.
5. Check the verification page for its status.
Security
- Only trusted and authorized issuers should be able to create certificate records.
- Verification pages should reveal only the details required for the check.
- Sensitive information and AWS credentials must be protected.
- Never commit passwords, secret keys, access tokens, or other credentials to GitHub.
Project Structure
The repository is expected to follow a structure similar to this:
real-paper/
├── frontend/       # Website and user interface
├── backend/        # Backend logic and APIs
├── aws/            # AWS configuration and infrastructure
├── database/       # Database scripts and documentation
├── certificates/   # Certificate templates and sample files
└── README.md
The folders can be adjusted as the project develops.
Contributing
Team members can contribute by following these steps:
1. Clone the repository.
2. Create a new branch for your task.
3. Make and test your changes.
4. Commit your work with a clear message.
5. Push your branch and open a pull request.
Please coordinate with the team before making changes to shared AWS resources or database structures.
Credits
Developed as a team project for the AWS hackathon.
## Team

- **Souradeep Panda** — [GitHub](https://github.com/ProRick2358Y)
- **Nilayan** — [GitHub](https://github.com/NilayanSingh)
- **Ayush** — [GitHub](https://github.com/Alexy-ak0)

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See the [`LICENSE`](LICENSE) file for the full license text.

