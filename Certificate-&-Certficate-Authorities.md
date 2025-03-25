## Certficate and Certificate Authorities Windows

###Intro
This journal will cover creating a root CA, creating custom cert templates, and deploying those templates through GPO using active directory.

### Installing CA
Add CA role to ad01 
1. On Server Manager, add roles and features. 
2. Select ad01 in the server pool as the destination server. 
3. Select Certificate Authority Role 

### Configuring the CA
1. Log in as an admin user
2. Ensure admin user is a member of Enterprise Admins group.  
> Users and computers > Domain Admin Account > Properties > Member Of
3. Select Certifacate Authroity Role
4. Setup Type: Enterprise CA
5. CA Type: Root CA
6. Create New Private Key
* SHA512
* 4096-bit key length
7. Add Common Name
8. Set the validity of the key
9. Finish Configuration

### Installing Features on Mgmt
1. In server manager select and manage and then add roles and features.
2. Select mgmt01 when prompted for destination server
3. Install Certificate Authority Management Tools feature
> Remote Server Administration Tools > Role Administration Tools > Active Directory Certificate Services Tools > Authority Management Tools
4. Install

### Creating Sub CA
Add CA role to mgmt01 
1. On Server Manager, add roles and features. 
2. Select mgmt01 in the server pool as the destination server. 
3. Select Certificate Authority Role 
3. Install both Certificate Authority and Certification Authority Web Enrollment
5. Finish the installation

### Configure Sub Ca
1. Log in as an admin user
2. Ensure admin user is a member of Enterprise Admins group.  
> Users and computers > Domain Admin Account > Properties > Member Of
3. Select Certificate Authority and Certifcation Authroity Web Enrollment
4. Setup Type: Enterprise CA
5. CA Type: Subordinate CA
6. Create New Private Key
* SHA512
* 4096-bit key length
7. Add Common Name
8. Set the validity of the key
9. Send the Certificate request to ad01
10. Finish Configuration

### Create Certifcate Template
While inside mgmt01 Authority Manager we will need to create the template Champ Lab Users"
1. Duplicate User Template inside the Certificate Templates Menu
2. Change the name to Champ Lab Users
3. Go to the extension tab inside the template
4. Edit Application Policies to include Smart Card Logon
5. In Subject Name uncheck everything related to email
6. In Security Tab click on authenticated users and Allow: Read, Write, Enroll, Autoenroll 
7. Apply Settings

### Create Group Policy For Enrollment
1. Open Group Policy Managment
2. Right Click on your domain and create a new GPO in the domain and link it in the same place.
3. Enter the Name: "Champ Lab Users"
4
