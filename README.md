# Azure Cloud VM deployment

# Objective
- A complete cloud infrastructure deployment project demonstrating VM provisioning, network security configuration, IAM setup, and web server deployment on Microsoft Azure.

## Project Overview
 This Project showcase cloud infrastructure deployment skills:
  - Viritual machine provisioning and configuration 
  - Network Security Group (firewall) configuration
  - Identity and Access management 
  - Securituy Hardening and best practices 
  - Web server installation and configuration

## Technologies Used
  - **Cloud Platform**: Microsoft Azure
  - **Operating system** Ubuntu Server 22.04 LTS
  - **Web Server**: NGINX
  - **Security**: Network Security Groupds, UFW Firewall
  - **Access Control**: Azure Role-based Access Control

## Deployment Steps
### 1. Access Management (RBAC)
  - Created a Role base and provide read only access
<img width="1459" height="582" alt="Screenshot 2025-10-23 at 2 48 09 PM" src="https://github.com/user-attachments/assets/3ae9b1eb-9092-431f-9ab1-1b2523023819" />

### 2. Resource Group Creation
  - Resource Group: myWebServerProject-rg
  - Region: East US 
<img width="1238" height="706" alt="Screenshot 2025-10-23 at 2 35 28 PM" src="https://github.com/user-attachments/assets/16b3646b-259b-44ef-976f-6eef7eb0421b" />

### 3. Virtual Machine Provisioning 
  - Selected Ubunty Server 22.4 LTS
  - Configured Standard_B1s instace for cost optimization
  - Set up SSH authentication
  - Configured public IP
<img width="1403" height="693" alt="Screenshot 2025-10-23 at 2 34 56 PM" src="https://github.com/user-attachments/assets/9cba8a08-e0e7-49d5-a84f-fc9e405f2f9d" />

### 4. Network Security Configuration
  - Configured inbound security rules:
  -  **SSH (22)**: Restricted to speciafic IP Addresses
  -  **HTTP (80)**: Open for web traffic
  -  **HTTPS ($$#)**: Open for secure web traffic 
<img width="1457" height="490" alt="Screenshot 2025-10-23 at 2 45 47 PM" src="https://github.com/user-attachments/assets/3099082d-9dcd-49ff-8a16-5b81df1bf4cb" />

<img width="1440" height="179" alt="Screenshot 2025-10-23 at 3 00 19 PM" src="https://github.com/user-attachments/assets/0630aede-413a-4747-948a-ed79272e511c" />

### 5. Web Server Installation 
  - SSH into the VM
<img width="982" height="649" alt="Screenshot 2025-10-23 at 2 38 24 PM" src="https://github.com/user-attachments/assets/3c1b3077-630e-4dbc-91c0-6972b13efdcf" />

  - sudo apt update && sudo apt upgrade -y ( making sure the system is up to date )
<img width="980" height="897" alt="Screenshot 2025-10-23 at 2 41 47 PM" src="https://github.com/user-attachments/assets/9820f654-c9f6-40ea-8e3a-cf2e50a658fd" />

  - sudo apt install nginx -y ( Installing Nginx web server)
<img width="984" height="253" alt="Screenshot 2025-10-23 at 2 42 20 PM" src="https://github.com/user-attachments/assets/5808c275-7002-447c-a2d6-385fd41f7334" />

<img width="1457" height="469" alt="Screenshot 2025-10-23 at 2 43 15 PM" src="https://github.com/user-attachments/assets/88a6746e-9043-449e-b16a-3c10a21f253a" />

### 6. Customize website deployemnt 
  - Create a simple HTML/CSS website
  - Configurted NGINX to serve content
  - Set appropriate file permission (644) * Owner (read & write) Groups (read) Others (read)
<img width="992" height="86" alt="Screenshot 2025-10-23 at 2 53 33 PM" src="https://github.com/user-attachments/assets/1cfb6be7-d78b-43b3-9c3f-4db63bb283a1" />

<img width="1464" height="745" alt="Screenshot 2025-10-23 at 2 54 16 PM" src="https://github.com/user-attachments/assets/14fb32c9-6479-4f24-b0e4-36c1fb580391" />

### 7. Security Hardening (enable UFW firewall)
  - sudo ufw allow 22/tcp
  - sudo ufw allow 80/tcp
  - sudo ufw 443/tcp
  - sudo ufw enable
<img width="589" height="859" alt="Screenshot 2025-10-23 at 3 04 47 PM" src="https://github.com/user-attachments/assets/faf324b6-3ad9-48fb-8b58-b330f11d01c0" />

### 8. Configure insights to monitor activities 
  - 
<img width="1460" height="662" alt="Screenshot 2025-10-23 at 2 55 42 PM" src="https://github.com/user-attachments/assets/c62fdaad-5f4f-46b2-a022-cbe4522696e2" />



## Skills Demonstrated
- Cloud Computing
- Linux System Administration
- Network Security
- Web Server Management 



























