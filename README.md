# SkyCast_Website

🌦️ Weather Forecast Website — AWS S3 + Terraform

A responsive, static weather forecast website hosted on Amazon S3 and deployed using Terraform Infrastructure as Code (IaC).
This project demonstrates how to automate AWS infrastructure provisioning and deploy a frontend weather application using Amazon S3 Static Website Hosting. Users can search for a city and retrieve weather information through the Open-Meteo public API.

🏗️ Architecture
       👤 User
          |
          v
    🌐 Web Browser
          |
          v
  ☁️ Amazon S3 Bucket
  (Static Website Hosting)
          |
          v
   🌍 Open-Meteo API
          |
          v
  📍 Geocoding & Weather
       Forecast Data
       
Infrastructure Deployment:
Terraform → AWS Provider → Amazon S3 → Website Deployment

✨ Key Features
🌍 Search weather information by city.
🌡️ Retrieve current weather conditions.
📅 Display weather forecast information.
🔎 Integrate Open-Meteo Geocoding API.
☁️ Host the website using Amazon S3.
⚙️ Automate infrastructure provisioning using Terraform.
📱 Responsive and user-friendly interface.
🔑 No API key required for the Open-Meteo demo.

🛠️ Technologies Used

TechnologyPurposeAmazon S3Static website hostingTerraformInfrastructure automationAWS CLIAWS resource managementHTML5Website structureCSS3Styling and responsive designJavaScriptFrontend functionalityOpen-Meteo APIWeather and forecast data

📂 Project Structure
weather-forecast-s3-terraform/
│
├── versions.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── terraform.tfvars.example
├── .gitignore
│
└── website/
    ├── index.html
    ├── style.css
    └── app.js
    
⚙️ Prerequisites
Before deploying this project, ensure you have:
An active AWS account.
AWS CLI installed.
Terraform >= 1.5.
IAM permissions to manage S3 resources.
Basic knowledge of HTML, CSS, JavaScript and Terraform.
Configure AWS CLI
aws configure
Verify your AWS credentials:
aws sts get-caller-identity

Important: Never hardcode AWS access keys in Terraform configuration files or upload credentials to GitHub.
🚀 Deployment Guide

Follow the steps below to deploy the Weather Forecast Website.
1. Clone the repository
git clone <repository-url>
cd weather-forecast-s3-terraform
2. Configure Terraform variables
cp terraform.tfvars.example terraform.tfvars
Update the required variable values in terraform.tfvars.
3. Initialize Terraform
terraform init
4. Format Terraform configuration
terraform fmt -recursive
5. Validate the configuration
terraform validate
6. Preview infrastructure changes
terraform plan
7. Deploy AWS infrastructure
terraform apply
Type yes to approve the deployment.
Terraform automatically provisions the S3 bucket, enables static website hosting, configures the required access policy and uploads the website files.
8. Access the website
After successful deployment, Terraform displays the website_endpoint output.
Open the generated endpoint in your browser to access the live weather dashboard.

🔄 Updating the Website
To update the website, modify the files inside the website/ directory.
Execute:
terraform plan
terraform apply
Terraform identifies the modified files and uploads the updated website content to Amazon S3.
🧹 Resource Cleanup
To remove all AWS resources created by Terraform, execute:
terraform destroy
Type yes to confirm.
Note: If force_destroy = true is enabled, Terraform can delete the S3 bucket and its contents. Ensure that no required data is stored in the bucket before cleanup.

🔐 Security Considerations
This demonstration uses public read access for S3 website hosting.
S3 static website endpoints support HTTP rather than HTTPS.
Never store confidential information in a publicly accessible bucket.
Keep AWS credentials outside the project repository.
Exclude terraform.tfvars, state files and sensitive files from Git commits.
For production deployments, use a private S3 bucket with Amazon CloudFront, Origin Access Control (OAC), HTTPS and suitable cache policies.

🐛 Troubleshooting
ProblemSolutionAccessDeniedVerify IAM permissions and AWS account restrictions.Bucket name already existsChange the bucket name prefix.Website displays 403Check S3 bucket policy and public access settings.Website files not updatedExecute terraform apply and hard-refresh the browser.Weather data not loadingCheck internet connectivity and browser console errors.Terraform validation errorVerify configuration syntax and provider settings.

💰 Cost Considerations
Amazon S3 storage and requests may incur charges.
AWS costs depend on resource usage and applicable pricing.
Open-Meteo API access for this demo does not require an API key.
Use terraform destroy after completing the demonstration to remove the AWS resources.

🎓 Learning Outcomes
By completing this project, you can understand:
Static website hosting using Amazon S3.
Infrastructure provisioning using Terraform.
AWS provider configuration.
S3 bucket policies and access management.
Automated website deployment.
Integration of third-party REST APIs.
Infrastructure as Code (IaC) concepts.

⭐ Project Highlights
Cloud Platform: Amazon Web Services (AWS)
Infrastructure as Code: Terraform
Hosting Service: Amazon S3 Static Website Hosting
Application Type: Static Weather Dashboard
External API: Open-Meteo

