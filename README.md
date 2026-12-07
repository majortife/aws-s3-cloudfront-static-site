# AWS S3 & CloudFront Static Website

A static HTML, CSS, and JavaScript website hosted in a private **Amazon S3** bucket and delivered over HTTPS via **Amazon CloudFront** using **Origin Access Control (OAC)**—documented in a [short deployment write-up on LinkedIn](https://lnkd.in/p/d7KcDWVk).

![Live site served via CloudFront](assets/cloudfront-deployment.jpeg)

## Architecture
Rather than making the S3 bucket public, the setup follows standard AWS static hosting practices:

1. **Private Origin (`Amazon S3`):** Stores `index.html`, `style.css`, and `script.js` with public bucket access blocked.
2. **CDN & Access Control (`Amazon CloudFront + OAC`):** Serves the site globally over HTTPS and restricts S3 read permissions strictly to the CloudFront distribution via Origin Access Control.
3. **CLI Deployment (`AWS CLI`):** Syncs local files directly to the S3 bucket using `aws s3 sync`.

## Project Structure
```text
├── assets/
│   └── cloudfront-deployment.jpeg
├── index.html
├── style.css
├── script.js
└── README.md
```

## Deployment
```bash
aws s3 sync . s3://<your-bucket-name> --exclude ".git/*" --exclude "assets/*" --exclude "README.md"
```
