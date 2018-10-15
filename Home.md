Welcome to the Shanu wiki!
This page contains basic concepts of LINUX...


 

# LINUX Learning:

### Topic 1: Installing and Configuring Apache Web Server on Ubuntu 18.04:
1. 	Installing Apache Web Server
1.	Run command to get updates of the Package:
* 	$ sudo apt update
2.	Then, install the apache2 package:
* 	$sudo apt install apache2
After confirming the installation, apt will install Apache and all required dependencies.
2.	 Adjusting the Firewall
* Before testing Apache, it's necessary to modify the firewall settings to allow outside access to the default web 
  ports. Assuming that you followed the instructions in the prerequisites, you should have a UFW firewall configured to 
  restrict access to your server.

* During installation, Apache registers itself with UFW to provide a few application profiles that can be used to enable or disable access to Apache through the firewall.
2.1	List the ufw application profiles by typing:
* 	$sudo ufw app list
* 	$sudo ufw allow ‘Apache Full’
* 	$sudo ufw status
2.2	Check Apache2 status at the end of the installation process:
* 	$sudo systemctl status apache2
* 	$hostname –I
3.	To manage Apache process we have following set of commands:
3.1 To stop apache Server we can type:
* 	$sudo systemctl stop apache2
3.2 To start Web Server:
* 	$sudo sytemctl start apache2
3.3 To stop and then start webserver:
* 	$sudo sytemctl restart apache2
3.4	If we are simply making configuration changes, Apache can often reload without dropping connection. To do this :
* 	$sudo sytemctl reload apache2
3.5 By Default apache is configured to start automatically when the server boot.If this is not we want we can disable this behaviour by:
* 	$sudo sytemctl disable apache2
3.6 To re enable the services to startup at boot, we can type:
* 	$sudo sytemctl enable apache2


**4.	Important Apache Files and Directories:**

**4.1	Content**
        : /var/www/html: The actual web content which by default only consists of the default apache page is served out of this directory. This can be changed by altering apache configuration files.

**4.2	Server Configuration:**

•	/etc/apache2: The Apache configuration directory. All of the Apache configuration files reside here.
•	/etc/apache2/apache2.conf: The main Apache configuration file. This can be modified to make changes to the Apache global configuration. This file is responsible for loading many of the other files in the configuration directory.
•	/etc/apache2/ports.conf: This file specifies the ports that Apache will listen on. By default, Apache listens on port 80 and additionally listens on port 443 when a module providing SSL capabilities is enabled.
•	/etc/apache2/sites-available/: The directory where per-site "Virtual Hosts" can be stored. Apache will not use the configuration files found in this directory unless they are linked to the sites-enabled directory (see below). Typically, all server block configuration is done in this directory, and then enabled by linking to the other directory with the a2ensite command.
•	/etc/apache2/sites-enabled/: The directory where enabled per-site "Virtual Hosts" are stored. Typically, these are created by linking to configuration files found in the sites-available directory with the a2ensite. Apache reads the configuration files and links found in this directory when it starts or reloads to compile a complete configuration.
•	/etc/apache2/conf-available/, /etc/apache2/conf-enabled/: These directories have the same relationship as the sites-available and sites-enabled directories, but are used to store configuration fragments that do not belong in a Virtual Host. Files in the conf-available directory can be enabled with the a2enconf command and disabled with the a2disconf command.
•	/etc/apache2/mods-available/, /etc/apache2/mods-enabled/: These directories contain the available and enabled modules, respectively. Files in ending in .load contain fragments to load specific modules, while files ending in .conf contain the configuration for those modules. Modules can be enabled and disabled using the a2enmod and a2dismod command.
****4.3	Server Logs
•	/var/log/apache2/access.log: By default, every request to your web server is recorded in this log file unless Apache is configured to do otherwise.
•	/var/log/apache2/error.log: By default, all errors are recorded in this file. The LogLeveldirective in the Apache configuration specifies how much detail the error logs will contain. 


**__**Topic 2: Setting up Virtual Host

****1.	Creating a directory
	Create a directory for “shanu.com”, using –p flag to create any necessary parent directory.
$sudo mkdir –p /var/www/shanu.com/html
2.	Assiging ownwership
	Assign ownership to the directory.
$sudo chown –R $USER:$USER /var/www/shanu.com/html
3.	Changing permission of the directory
	The permission of our we roots should be correct if we haven’t modified our umask value, but we can make sure by typing:
$sudo chmod –R 755 /var/www/shanu.com
4.	Creating sample Index.html page
$sudo vim /var/www/shanu.com/html/index.html
Above command will open an editor file in which write the following code:
<html>
	<head>
		<title>Welcome to Shanu.com</title>
	</head>
	<body>
		<h1>Success! Shanu.com Server Block is working!</h1>
	</body>
</html>
Save and exit when you are finished.
5.	Make a VirualHost file
	Make a new host file at /etc/apache2/sites-available/shanu.com.conf
$sudo vim /etc/apache2/sites-available/shanu.com.conf
Now, type the following block , updated for our new directory and domain name.
<VirualHost *:80>
	ServerAdmin	admin@shanu.com
	ServerName	shanu.com
	ServerAlias	www.shanu.com
	DocumentRoot	/var/www/shanu.com/html
	ErrorLog	${APACHE_LOG_DIR}/error.log
	Customlog	${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
6.	Enabling the site conf file
	Enable the conf file with help of a2ensite command.
$sudo a2ensite shanu.com.conf
7.	Disabling default site conf
	Disable deaulf site conf defined as 000-default.conf
$sudo a2dissite 000-default.conf
8.	Test for configuration errors
$sudo apache2ctl configtest
9.	Adding server ip to host file
	Alter /etc/hosts file to insert the server ip and domain name so that server may recognise the domain and resolve accordingly.
$sudo vim /etc/hosts
 In the editor window writ the server ip and domain name:
192.168.153.130	www.shanu.com
Save and exit.
10.	Restarting the Apache Web Server
	Now restart the Apache Server to implement these changes using this command.
$sudo systemctl apache2 restart
 
Topic 3: IP-based virtual hosting
1.	Creating multiple IP addresses on single network interface
	To setup IP-based virtual hosting, you must have more than one IP address assigned to your Linux machine. Setting up multiple IP addresses on a single network interface is called IP aliasing. IP aliasing is very useful if you have only one network interface card.

	To do this, you need to edit the “/etc/network/interfaces” file
$sudo vim /etc/network/hosts
Add the following lines
	auto eth0
	iface eth0 inet static
	address 192.168.1.227
	netmask 255.255.255.0
	gateway 192.168.1.1
	dns-nameservers 8.8.8.8
 	
	auto eth0:1
	iface eth0:1 inet static
	address 192.168.1.228
	netmask 255.255.255.0

	Save and exit
2.	Setup Multiple Instances of Apache
	To setup multiple ports, you need to edit “/etc/apache2/ports.conf”.
$sudo vim /etc/apache2/ports.conf

Add following lines:
Listen 192.168.153.130:80
Listen 192.168.153.130:8080

Save and Exit
3.	Restart Apache Server
	Restart apache web server to take these changes affect
$sudo systemctl apache2 restart
4.	Create Virtual Directories
	Create two directories for websites “www.shanu.com”, “www.abc.com” under Apache default DocumentRoot directory.
$sudo mkdir –p /var/www/shanu.com/html
$sudo mkdir –p /var/www/abc.com/html

5.	Assiging ownwership
	Assign ownership to the directory.
$sudo chown –R $USER:$USER /var/www/shanu.com/html
$sudo chown –R $USER:$USER /var/www/abc.com/html
6.	Changing permission of the directory
	The permission of our we roots should be correct if we haven’t modified our umask value, but we can make sure by typing:
$sudo chmod –R 755 /var/www/shanu.com
$sudo chmod –R 755 /var/www/abc.com

7.	Creating sample Index.html page
	We will create a simple index html page for each Directory.
$sudo vim /var/www/shanu.com/html/index.html
Above command will open an editor file in which write the following code:
<html>
	<head>
		<title>Welcome to Shanu.com</title>
	</head>
	<body>
		<h1>Success! Shanu.com Server Block is working!</h1>
	</body>
</html>
Save and exit when you are finished. Now, for abc.com

$sudo vim /var/www/abc.com/html/index.html
Above command will open an editor file in which write the following code:
<html>
	<head>
		<title>Welcome to ABC!</title>
	</head>
	<body>
		<h1>Hi! This is ABC, Welcome!</h1>
	</body>
</html>
Save and exit when you are finished.
8.	Make a VirualHost file
	Make a new host file at for each directory at /etc/apache2/sites-available/shanu.com.conf and /etc/apache2/sites-available/abc.com.conf respectively

$sudo vim /etc/apache2/sites-available/shanu.com.conf
Now, type the following block , updated for our new directory and domain name.
 
<VirtualHost 192.168.153.130:80>
	ServerAdmin	admin@shanu.com
	ServerName	shanu.com
	ServerAlias	www.shanu.com
	DocumentRoot	/var/www/shanu.com/html
	ErrorLog	${APACHE_LOG_DIR}/error.log
	Customlog	${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
Save and exit. Similarly for abc.com
$sudo vim /etc/apache2/sites-available/abc.com.conf
Now, type the following block , updated for our new directory and domain name.
<VirualHost 192.168.153.130:8080>
	ServerAdmin	webmaster@abc.com
	ServerName	abc.com
	ServerAlias	www.abc.com
	DocumentRoot	/var/www/abc.com/html
	ErrorLog	${APACHE_LOG_DIR}/error.log
	Customlog	${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
9.	Enabling the site conf file
	Enable the conf file with help of a2ensite command.
$sudo a2ensite shanu.com.conf
$sudo a2ensite abc.com.conf
10.	Test for configuration errors
$sudo apache2ctl configtest
11.	Adding server ip to host file
	Alter /etc/hosts file to insert the server ip and domain name so that server may recognise the domain and resolve accordingly.
$sudo vim /etc/hosts
 In the editor window writ the server ip and domain name:
192.168.153.130	www.shanu.com
192.168.153.130	www.abc.com

Save and exit.
12.	Restarting the Apache Web Server
	Now restart the Apache Server to implement these changes using this command.
$sudo systemctl apache2 restart
13.	To Test the Configuration
	To Test the above configuration enter the server ip address in the browser followed by port no. Example:
192.168.153.130:80
192.168.153.130:8080 
Topic 4: Name Based Virtual Hosting
	The Only change that will be here other than IP Based Virtual Hosting is in the site conf file:
1.	Alteration in Virtual Host file
	Make the alteration in /etc/apache2/sites-available/shanu.com.conf file.
$sudo vim /etc/apache2/sites-available/shanu.com.conf
<VirualHost 192.168.153.130:80>
	ServerAdmin	admin@shanu.com
	ServerName	shanu.com
	ServerAlias	www.shanu.com
	DocumentRoot	/var/www/shanu.com/html
	ErrorLog	${APACHE_LOG_DIR}/error.log
	Customlog	${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

We will write another block in the same file for the other domain name:

<VirualHost 192.168.153.130:80>
	ServerAdmin	admin@test.com
	ServerName	test.com
	ServerAlias	www.test.com
	DocumentRoot	/var/www/shanu.com/html
	ErrorLog	${APACHE_LOG_DIR}/error.log
	Customlog	${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

Now save and exit.

Thic block will enable us to access one ip address with two different domain names.

2.	Change the Hosts file
	Make a few changes in /etc/hosts file to let the system now of the changes in DNS.
$sudo vim /etc/hosts
192.168.153.130:80	www.shanu.com
192.168.153.130:80	www.test.com
 
Topic 5: Hosting a PHP webpage
1.	Perquisite: 
	A Machine which has LAMP configured.
	As we have already installed Apache2 in our Machine, we will now start with installing MySql server and PHP.
2.	Installing MySql Server
	MySQL is a database management system. Basically, it will organize and provide access to databases where your site can store information.
	Again, use apt to acquire and install this software:
$sudo apt install mysql-server
	Enter Y to continue
	When the installation is complete, run a simple security script that comes pre-installed with MySQL which will remove some dangerous defaults and lock down access to your database system. Start the interactive script by running:
$sudo mysql_secure_installation
	This will ask if you want to configure the VALIDATE PASSWORD PLUGIN.
	Answer Y for yes, or anything else to continue without enabling.
	If you answer “yes”, you'll be asked to select a level of password validation. Keep in mind that if you enter 2 for the strongest level, you will receive errors when attempting to set any password which does not contain numbers, upper and lowercase letters, and special characters, or which is based on common dictionary words.
	If you are happy with your current password, enter N for "no" at the prompt.
	For the rest of the questions, press Y and hit the ENTER key at each prompt. This will remove some anonymous users and the test database, disable remote root logins, and load these new rules so that MySQL immediately respects the changes you have made.
	If you prefer to use a password when connecting to MySQL as root, you will need to switch its authentication method from auth_socket to mysql_native_password. To do this, open up the MySQL prompt from your terminal:
$sudo mysql
	Next, check which authentication method each of your MySQL user accounts use with the following command:
mysql> SELECT user,authentication_string,plugin,host FROM mysql.user;
	We can see that the root user does in fact authenticate using the auth_socket plugin. To configure the root account to authenticate with a password, run the following ALTER USER command.
	mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1@Qwertyuiop';
	Then, run FLUSH PRIVILEGES which tells the server to reload the grant tables and put your new changes into effect:
	mysql> flush privileges;
 
3.	Installing PHP
	PHP is the component of your setup that will process code to display dynamic content. It can run scripts, connect to your MySQL databases to get information, and hand the processed content over to your web server to display.
	Once again, leverage the apt system to install PHP. In addition, include some helper packages this time so that PHP code can run under the Apache server and talk to your MySQL database:
$sudo apt install php libapache2-mod-php php-mysql
	you will want to modify the way that Apache serves files when a directory is requested. Currently, if a user requests a directory from the server, Apache will first look for a file called index.html. We want to tell the web server to prefer PHP files over others, so make Apache look for an index.php file first.
	To do this, type this command to open the dir.conf file in a text editor with root privileges:
$sudo vim /etc/apache2/mods-enabled/dir.conf
* 	Move the PHP index file (highlighted above) to the first position after the DirectoryIndex specification
* 	After this, restart the Apache web server in order for your changes to be recognized. Do this by typing this:
$sudo systemctl restart apache2
4.	****Creating a Web Page
4.1	****Configure The "php.ini" File
* 	First, ensure that PHP is configured to allow file uploads.
* 	In your "php.ini" file, search for the file_uploads directive, and set it to On:
file_uploads = On
4.2	Create The HTML Form
* 	Next, create an HTML form that allow users to choose the image file they want to upload and name it index.html:


<!DOCTYPE html>
<html>
<body>

<form action="upload.php" method="post" enctype="multipart/form-data">
    Select image to upload:
    <input type="file" name="fileToUpload" id="fileToUpload">
    <input type="submit" value="Upload Image" name="submit">
</form>

</body>
</html>
 
4.3	Create The Upload File PHP Script


* 	The "upload.php" file contains the code for uploading a file:
<?php
$target_dir = "uploads/";
$target_file = $target_dir . basename($_FILES["fileToUpload"]["name"]);
$uploadOk = 1;
$imageFileType = strtolower(pathinfo($target_file,PATHINFO_EXTENSION));
// Check if image file is a actual image or fake image
if(isset($_POST["submit"])) {
    $check = getimagesize($_FILES["fileToUpload"]["tmp_name"]);
    if($check !== false) {
        echo "File is an image - " . $check["mime"] . ".";
        $uploadOk = 1;
    } else {
        echo "File is not an image.";
        $uploadOk = 0;
    }
}
// Check if file already exists
if (file_exists($target_file)) {
    echo "Sorry, file already exists.";
    $uploadOk = 0;
}
// Check file size
if ($_FILES["fileToUpload"]["size"] > 500000) {
    echo "Sorry, your file is too large.";
    $uploadOk = 0;
}
// Allow certain file formats
if($imageFileType != "jpg" && $imageFileType != "png" && $imageFileType != "jpeg"
&& $imageFileType != "gif" ) {
    echo "Sorry, only JPG, JPEG, PNG & GIF files are allowed.";
    $uploadOk = 0;
}
// Check if $uploadOk is set to 0 by an error
if ($uploadOk == 0) {
    echo "Sorry, your file was not uploaded.";
// if everything is ok, try to upload file
} else {
    if (move_uploaded_file($_FILES["fileToUpload"]["tmp_name"], $target_file)) {
        echo "The file ". basename( $_FILES["fileToUpload"]["name"]). " has been uploaded.";
    } else {
        echo "Sorry, there was an error uploading your file.";
    }
}
?>
 
5.	Configuring Apache

 
* 	First, we set up a directory for our demo.com domain, then we create an index.php file, and finally, we set some filesystem permissions:
$sudo mkdir -p /var/www/demo.com
$sudo chmod –R 755 /var/www/demo.com
* 	To see this page, the last step is to set up a Virtual Host file for Apache for our domain:
$sudo vim /etc/apache2/sites-available/demo.com.conf
* 	Now, type the following block, updated for our new directory and domain name.
<VirtualHost 192.168.153.130:80>
	ServerAdmin	admin@demo.com
	ServerName	demo.com
	ServerAlias	www.demo.com
	DocumentRoot	/var/www/demo.com/html
	ErrorLog	${APACHE_LOG_DIR}/error.log
	Customlog	${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
* 	Edit your local /etc/hosts file by adding a line with your IP address and domain name. Be sure to change the “192.168.153.130” to match the IP address of your domain:
$sudo vim /etc/hosts
Change the following in the file.
192.168.153.130:80	www.demo.com

### LDAP
