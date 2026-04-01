# 🚀 AWS Static Website Hosting using S3 + CloudFront + ACM + Route 53

## 📌 Project Overview

This project demonstrates how to deploy a **secure static website on AWS** using:

* **Amazon S3** → stores static files 
* **Amazon CloudFront** → global CDN for fast content delivery
* **AWS Certificate Manager (ACM)** → SSL/TLS certificate for HTTPS
* **Amazon Route 53** → custom domain DNS mapping

The setup ensures:

* ✅ Fast global delivery
* ✅ HTTPS enabled
* ✅ HTTP → HTTPS redirect
* ✅ Private S3 bucket (not public)
* ✅ CloudFront access using OAC
* ✅ Production-ready custom domain


## 🏗️ Architecture

User → Route 53 → CloudFront → Private S3 Bucket
                     ↓
                 ACM SSL Certificate

## 🛠️ Tech Stack

* AWS S3
* AWS CloudFront
* AWS ACM
* AWS Route 53
* HTML/CSS/JavaScript


## 📂 Project Workflow

### Step 1: Create S3 Bucket

Create an S3 bucket with your domain name.

Example:

`
hema.aluru.site

### Important Settings

* Keep **Block all public access = ON**
* Upload website files:

  * `index.html`
  * `style.css`
  * `script.js`
  * assets/images


## 🔐 Step 2: Configure Bucket Policy for CloudFront OAC

Use bucket policy to allow only CloudFront.


{
  "Version": "2008-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET/*",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"
        }
      }
    }
  ]
}

## 🌍 Step 3: Create CloudFront Distribution

Create a CloudFront distribution with:

### Origin

* Select **S3 REST bucket endpoint**
* Enable **Origin Access Control (OAC)**

### Default Root Object

index.html

### Viewer Protocol Policy

Redirect HTTP to HTTPS


### Alternate Domain Name (CNAME)


hema.aluru.site
www.hema.aluru.site

## 🔒 Step 4: Create SSL Certificate in ACM

> ⚠️ Important: For CloudFront, create ACM certificate in **us-east-1** only.

Add:

* `hema.aluru.site`
* `www.hema.aluru.site`

Validate using Route 53 DNS validation.

Once issued, attach the certificate to CloudFront.


## 🌐 Step 5: Configure Route 53

Create **A Record (Alias)**:

Record Type: A
Alias: Yes
Target: CloudFront Distribution

This maps:
https://hema.aluru.site


to your CloudFront URL.


## ✅ Final Result

Your static website becomes available at:


https://hema.aluru.site

With:

* automatic SSL
* CDN caching
* global low latency
* secure S3 access


# 🧯 Troubleshooting Guide

## ❌ 1) AccessDenied XML Error

### Error

<Error>
  <Code>AccessDenied</Code>
  <Message>Access Denied</Message>
</Error>

### Causes

* `index.html` missing in bucket root
* Default root object not set
* Wrong S3 origin endpoint
* Missing bucket policy
* OAC not attached

### Fix

* Set CloudFront root object:

index.html

* Use **S3 REST endpoint**, not website endpoint
* Verify bucket policy distribution ARN
* Create invalidation:

/*


## ❌ 2) SSL Certificate Not Working

### Problem

HTTPS fails or certificate not visible.

### Fix

* ACM certificate must be created in:

us-east-1


* Ensure domain validation completed
* Attach correct certificate in CloudFront


## ❌ 3) Route 53 Domain Not Opening

### Causes

* Alias record not pointing to CloudFront
* NS records missing at domain registrar
* Propagation delay

### Fix

* Verify hosted zone NS records
* Check A Alias target
* Wait 5–15 minutes


## ❌ 4) Website Changes Not Reflecting

### Cause

CloudFront cache still serving old files.

### Fix

Create invalidation:

/*


## ❌ 5) CSS/JS Files 403 Error

### Cause

Files inside subfolder but wrong relative paths.

### Fix

Use:

<link rel="stylesheet" href="./style.css">

or absolute:


<link rel="stylesheet" href="/style.css">


## ❌ 6) SPA Refresh Gives 403

For React/Vue/Angular apps, refreshing routes like `/about` may give 403.

### Fix

CloudFront → Error Pages:

* 403 → `/index.html`
* 404 → `/index.html`
* Response code: `200`


# 📈 Resume Value / DevOps Skills Demonstrated

This project highlights:

* AWS S3
* CDN (CloudFront)
* HTTPS/SSL
* DNS (Route 53)
* Security with OAC
* Caching and invalidation
* Production deployment
* Troubleshooting 403 errors

Perfect for:

* **Cloud Engineer Resume**
* **DevOps Resume**
* **AWS Projects Portfolio**

---

# 🏁 Conclusion

This project is a **real-world production-grade static website deployment** using AWS best practices.

It demonstrates cloud fundamentals, security, CDN optimization, SSL, and DNS mapping—making it highly valuable for **DevOps, Cloud, and SRE interviews**.
