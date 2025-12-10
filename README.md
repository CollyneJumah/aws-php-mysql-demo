## Bootstrap Admin Dashboard
This project is the ultimate guide students build alongside instructor. It covers all technical key concepts including:
- HTML
- CSS3
- Bootstrap.
- MySQL
- PHP

As per the development of the project, Bootstrap Version 5.2  was used. Should their be any newest update. Instructor is advised to use the latest version.

### Screenshots
#### 1. Desktop screensize:
![dashboard](screenshots/nesthub.png)

#### 2. Tablet Mode
![responsive](screenshots/ipad.png)

#### 3. Smartphone
![responsive](screenshots/smartphone.png)

## How to Set Up the project Locally ?

- Clone the repository
- Add the folder structure in your local server i.e XAMPP/WAMPP/LAMPP
- Access on the browser/

## Hosting the Web Application on AWS
- Follow this guide to host the webapp on AWS. 
> Before setup ensure you have created VPC Networking infrastructure. Follow steps  [here](https://docs.google.com/document/d/e/2PACX-1vTf5IHZC14ur4YbpYVqwoZF021wYLq2NP9q3jMi6qsxtvt8BvTlWsUaTokxtxjsQgmssJH0yChj3-MP/pub).

- You can access Architectural diagram directly [here](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=ArchitectingOnAWS.drawio&page-id=usa7Wg-RU7XwfYQYvwfy&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1H-4lwLz1-z8925bTEr5z2XuY71UdtO78%26export%3Ddownload)
### Step #1: Create an Instance in one of the Public subnet.
Create Instance with the following configurations:
- Instance Name: [yourname-server]
- CIDR: 12.0.0.0/16
- User data script (COPY AS A WHOLE):
```
#!/bin/bash
# Update and upgrade packages
sudo dnf update -y
# Install GIT
sudo dnf install git -y
# Install Apache web server
sudo dnf install -y httpd wget php-fpm php-mysqli php-json php php-devel mariadb105

# Start the Apache service
sudo systemctl start httpd
# Enable Apache to start automatically on boot
sudo systemctl enable httpd
# Navigate to html
cd /var/www/html/
# clone git repository and add the files 
git clone https://github.com/Jumah-Dev/studentapp.git .
```

> The script install all necessary installations of PHP and MySQL engine.

### Security Group
- Create two security Group
1. public-sg should allow server to have access to the internet.
1. Allow SSH through port:22

- Private-SG 
1. Inbound rule that allows MySQL port:3306 from the public-sg

### Access your server through SSH 
- Access the webserver created using SSH ? SSH runs on port:22

### Navigate to the application webserver:
`cd /var/www/studentapp/logics/`
- List to view available files: 
#### Edit dbconnection.php file
- `nano dbconnection.php`
#### Update the connections using DB Links you created 
- server_url= (REPLACE WITH CONNECTION ENDPOINT URL)
- password (REPLACE WITH PASSWORD YOU CREATED)
- username: (REPLACE WITH USERNAME YOU CREATED)
- dbname : REPLACEWITHDATABASENAME

## Access MySQL commandline to perform initial SQL Queries
- Connect from MySQL command-line client (unencrypted); You will be prompted for password:

`mysql -h REPLACE_WITH_CONNECTION_ENDPOINT -P 3306 -u _REPLACE_WITH_USERNAME_ -p`
> For the `-h` parameter, replace the DNS name (endpoint) for the DB instance
> For the `-P` parameter, substitute the port for the DB instance. (3306)
> For the `-u` parameter, replace it with master user
> Enter master user password

### Navigate to access the database you created while settting up RDS DB engine
- Run the following command: `show databases;`
- To use the database you created, run: `use DATABASE_NAME;`

### Create Table (copy entire query):
```
CREATE TABLE `enrollment` ( `id` INT NOT NULL AUTO_INCREMENT , `fullname` VARCHAR(45) NOT NULL , `gender` VARCHAR(45) NOT NULL , `email` VARCHAR(45) NOT NULL , `course` VARCHAR(45) NOT NULL, `phonenumber` VARCHAR(45) NOT NULL , PRIMARY KEY (`id`)) ENGINE = InnoDB;
```

### Add data  (copy entire query)

```
INSERT INTO `enrollment` 
(`id`, `fullname`,  `course`,   `email`, `gender`,`phonenumber`) VALUES
(NULL, 'Amanda Nunes','AWS Solutions Architect ',        'anunes@ufc.com',   'Male',     '012345 678910'),
(NULL, 'Alexander Volkanovski',   'AWS Solutions Architect',  'avolkanovski@ufc.com', 'Male', '012345 678910'),
(NULL, 'Khabib Nurmagomedov',      'Cloud DevOps', 'knurmagomedov@ufc.com','Female', '012345 678910'),
(NULL, 'Kamaru Usman',      'Cloud DevOps',        'kusman@ufc.com',  'Male',      '012345 678910'),
(NULL, 'Israel Adesanya',      'AWS Cloud Developer',     'iadesanya@ufc.com','Female',     '012345 678910'),
(NULL, 'Henry Cejudo',       'AWS Solutions Architect',       'hcejudo@ufc.com', 'Female',      '012345 678910'),
(NULL, 'Valentina Shevchenko',   'AWS Solutions Architect',   'vshevchenko@ufc.com', 'Male',  '012345 678910'),
(NULL, 'Tyron Woodley',       'AWS Solutions Architect',      'twoodley@ufc.com','Male',      '012345 678910'),
(NULL, 'Rose Namajunas',        'AWS Cloud Developer',   'rnamajunas@ufc.com','Male',    '012345 678910'),
(NULL, 'Tony Ferguson',        'AWS Cloud Developer',    'tferguson@ufc.com',  'Male',   '012345 678910'),
(NULL, 'Jorge Masvidal',       'AWS Cloud Practitioner',    'jmasvidal@ufc.com', 'Female',    '012345 678910'),
(NULL, 'Nate Diaz',        'AWS Cloud Practitioner ',        'ndiaz@ufc.com',  'Male',       '012345 678910'),
(NULL, 'Conor McGregor',       'AWS Solutions Architect ',    'cmcGregor@ufc.com','Male',     '012345 678910'),
(NULL, 'Cris Cyborg',        'AWS Cloud Practitioner ',      'ccyborg@ufc.com', 'Male',      '012345 678910'),
(NULL, 'Tecia Torres',       'AWS Cloud Practitioner',      'ttorres@ufc.com',  'Male',     '012345 678910'),
(NULL, 'Ronda Rousey',       'AWS Cloud Practitioner ',      'rrousey@ufc.com','Female',       '012345 678910'),
(NULL, 'Holly Holm',       'AWS Solutions Architect',        'hholm@ufc.com', 'Male',        '012345 678910'),
(NULL, 'Joanna Jedrzejczyk',  'AWS Cloud Developer ', 'jjedrzejczyk@ufc.com','Male',  '012345 678910');
```
-- SELECT all records

`SELECT * FROM table`