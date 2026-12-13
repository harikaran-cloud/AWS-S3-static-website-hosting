# AWS S3 Project – Static Website Hosting

## HJ SKINCARE – E-Commerce Website

### Project Overview

This hands-on AWS project demonstrates how to deploy a responsive, multi-page static e-commerce website using Amazon S3.

HJ SKINCARE is a skincare e-commerce demonstration website featuring product collections, promotional offers and a client-side shopping cart.

The project focuses on cloud storage, static website deployment, access management and troubleshooting without provisioning traditional web servers.

### Project Objectives

- Understand Amazon S3 and object storage.
- Deploy a static website on AWS.
- Configure bucket policies and public access.
- Understand serverless website hosting.
- Troubleshoot website accessibility issues.

### Architecture

End User → Web Browser → S3 Website Endpoint → Amazon S3 Bucket → Static Website Files

### AWS Configuration

| Component | Configuration |
|---|---|
| AWS Service | Amazon S3 |
| AWS Region | Asia Pacific (Mumbai) |
| Region Code | ap-south-1 |
| Bucket Name | my-first-website-hari |
| Static Website Hosting | Enabled |
| Index Document | index.html |
| Access Permission | Public Read |
| Permission Method | Bucket Policy |

### Technologies Used

- Amazon Web Services (AWS)
- Amazon S3
- HTML5
- CSS3
- JavaScript
- GitHub

### Implementation Steps

1. Logged in to the AWS Management Console.
2. Created an Amazon S3 bucket in the Mumbai region.
3. Configured Object Ownership and public access settings.
4. Uploaded HTML, CSS, JavaScript and image files.
5. Enabled Static Website Hosting.
6. Configured index.html as the index document.
7. Added a bucket policy with s3:GetObject permission.
8. Troubleshot the HTTP 403 Forbidden error.
9. Accessed the website using the S3 website endpoint.

### Website Features

- Professional skincare e-commerce interface
- Responsive website layout
- Home, Shop and Offers pages
- Product images and descriptions
- Sample product pricing and discounts
- Client-side shopping cart

### Project File Structure

```
aws-s3-static-website-hosting/
├── index.html
├── shop.html
├── offers.html
├── style.css
├── script.js
├── images/
├── screenshots/
└── README.md
```

### Troubleshooting

**Issue: HTTP 403 Forbidden Error**

The website initially returned a 403 Forbidden error due to access permission restrictions.

**Resolution:**

- Reviewed Block Public Access settings.
- Configured the S3 bucket policy.
- Granted public read access using s3:GetObject.
- Retested the website endpoint.

### Security Considerations

- Public access is intended only for website content.
- The public bucket policy does not grant upload or delete permissions.
- Sensitive files and AWS credentials must not be uploaded.
- The native S3 website endpoint uses HTTP. HTTPS can be implemented using Amazon CloudFront as a future enhancement.

### Key Learnings

- Amazon S3 bucket creation and configuration
- Object storage management
- Static website deployment
- Bucket policy configuration
- AWS access management
- HTTP 403 error troubleshooting
- Serverless cloud architecture
- Cloud resource cost management

### Future Enhancements

- Amazon CloudFront integration
- HTTPS using AWS Certificate Manager
- Custom domain using Amazon Route 53
- CI/CD pipeline using GitHub Actions
- Automated website deployment

### Live Website

http://my-first-website-hari.s3-website.ap-south-1.amazonaws.com/

Availability depends on whether the AWS hosting resources remain active.

### Project Limitations

This project is developed for educational and portfolio purposes. Product prices and discounts are samples. The website does not include a real payment gateway, database or order processing backend.

### Author

**Harikaran**

AWS Cloud | DevOps | Cloud Engineering

GitHub: https://github.com/harikaran-cloud
