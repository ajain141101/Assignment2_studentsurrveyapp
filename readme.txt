# Aahan Jain - HW Submission

## Deployed Websites

1. **S3 Static Website**
   - Homepage + Survey Form: [S3 URL](http://assignment1-g01522443.s3-website-us-east-1.amazonaws.com/)

2. **EC2 Web Server**
   - Homepage + Survey Form: [EC2 URL](http://54.221.127.97
)


## Deployment Steps

### 1. S3 Bucket Setup
1. Logged into AWS S3 Console.
2. Created a new bucket and enabled **public access**.
3. Uploaded `index.html`, `survey.html`, images, and CSS files.
4. Enabled **Static Website Hosting** in bucket properties.
5. Copied the **Endpoint URL** (used above as S3 URL).

### 2. EC2 Deployment
1. Launched an **EC2 instance** (Amazon Linux 2) with HTTP port 80 open in Security Group.
2. Connected to the instance via SSH.
3. Installed Apache web server: `sudo yum install httpd -y`
4. Copied website files to `/var/www/html/` using `scp` or `cp`.
5. Started Apache service: `sudo systemctl start httpd`
6. Accessed the site using the **Public IPv4 address** (used above as EC2 URL).

---

## Notes
- Tested both URLs to ensure homepage and survey page work.
- All required HTML files, CSS, and images are included in this submission zip.


##Error Page:
When navigating the website, if you click on the "About", "Contact", or "Projects" links, 
you will be directed to the custom error page (error.html). 
This demonstrates that the error page is properly configured and running on the server.
