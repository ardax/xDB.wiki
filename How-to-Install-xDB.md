1. Clone or download xDB repository from Github onto your machine

2. Make sure that PHP and MongoDB is installed on your machine. 

3. Copy the contents of the "web" folder into a folder under the root folder of your web server such as Apache. Assume that you choose the name "xdb" and have Apache and Ubuntu, then files under web folder will be copied under "/var/www/xdb" or "/var/www/html/xdb". Now, if you use your local machine as a web server. 

4. If you are using PHP v7, then you also need to setup [[alcaeus' mongo-php-adapter|https://github.com/alcaeus/mongo-php-adapter]]. Copy the "vendor" folder of the mongo-php-adaptor under the "xdb" folder.

5. Set the address of mongo db in the "php/utils.php" file. Without doing that, when you try to see the content of xdb folder with your web browser, it will show an error message.

6. Change the '$salt' value in the "php/utils.php". This is one layer of security around saved user passwords in the xDB. Note that xDB does not keep passwords in plain text is uses crypt function of PHP and adds "salt" onto that to make it more secure. Note that you cannot change the salt after setting up the xDB. Also make sure that you do not share the salt value publicly. Otherwise saved passwords in the xDB becomes vulnerable to being decoded.

7. Now you need to set the admin account. Enter the address of newly setup xDB into your web browser. If everything is ok so far, then it requests you to enter a password for admin account. Enter the same password twice. This will create an admin account in the xDB so that you can create user accounts.


Optionally, you may set the database name of XDB. By default, it is 'XDB' as defined in 'php/utils.php' 
