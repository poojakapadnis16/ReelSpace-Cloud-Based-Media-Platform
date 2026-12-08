# 🚀 ReelSpace – Cloud-Based Media Sharing Platform

ReelSpace is a cloud-based media sharing web application developed using PHP and AWS services. It allows users to upload and explore video and image content, with media files stored in Amazon S3 and application data managed through Amazon RDS (MySQL).

## 📌 Project Overview

The main objective of ReelSpace is to understand how multiple AWS services can be integrated to build and deploy a cloud-based web application.

## 🏗️ Architecture

**Application Workflow:**

1. Users access the ReelSpace application.
2. The application is hosted on Amazon EC2.
3. Nginx handles incoming web requests.
4. PHP processes media upload requests.
5. Uploaded media files are stored in Amazon S3.
6. Reel information is stored in Amazon RDS (MySQL).
7. PHP API retrieves reel details from the database.
8. Media delivery through CloudFront is planned for CDN integration.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Application hosting |
| Nginx | Web server |
| PHP | Backend development |
| Amazon S3 | Media file storage |
| Amazon RDS | Database management |
| MySQL | Relational database |
| AWS CloudFront | CDN integration (in progress) |
| HTML | Frontend structure |
| CSS | User interface |
| JavaScript | Dynamic content loading |
| Composer | PHP dependency management |
| AWS SDK for PHP | AWS service integration |

## ✨ Key Features

- Upload videos and images.
- Store media files in Amazon S3.
- Store reel details in MySQL database.
- Retrieve reel information using a PHP API.
- Dynamically display uploaded reels.
- Responsive user interface.
- Cloud-based application deployment.

## 📂 Project Structure

```text
ReelSpace/
│
├── index.html
├── reels.html
├── upload.php
├── getreels.php
├── composer.json
├── composer.lock
├── vendor/
└── uploads/
```

## ⚙️ AWS Services Configuration

### 1. Amazon EC2
- Launched an EC2 instance.
- Configured the Linux environment.
- Installed and configured Nginx and PHP-FPM.
- Deployed the application.

### 2. Amazon S3
- Created an S3 bucket for media storage.
- Integrated S3 with PHP using AWS SDK.
- Implemented media file uploads.

### 3. Amazon RDS
- Created a MySQL database.
- Connected the PHP application to RDS.
- Stored reel information in the database.

### 4. AWS CloudFront
- CDN integration is planned to deliver media content efficiently.

## 🚀 Future Enhancements

- Complete CloudFront CDN integration.
- Implement user authentication.
- Add video compression.
- Add pagination and search functionality.
- Improve media delivery and performance.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- AWS cloud infrastructure.
- EC2 application deployment.
- S3 integration using PHP.
- RDS database connectivity.
- PHP API development.
- Nginx and PHP-FPM configuration.
- Troubleshooting cloud application issues.

## 👩‍💻 Author

**Pooja Kapadnis**

Computer Engineering Graduate | Cloud & DevOps Learner

