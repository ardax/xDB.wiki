1. Clone or download xDB repository from Github onto your machine

2. Make sure that PHP and MongoDB is installed on your machine. If you are using PHP v7, then you also need to setup [[alcaeus' mongo-php-adapter|https://github.com/alcaeus/mongo-php-adapter]].

3. Copy the contents of the "web" folder into a folder under the root folder of your web server such as Apache. Assume that you choose the name "xdb" and have Apache and Ubuntu, then files under web folder will be copied under "/var/www/xdb" or "/var/www/html/xdb". Now, if you use your local machine as a web server. 

4. Set the address of mongo db in the "php/utils.php" file. Without doing that, when you try to see the content of xdb folder with your web browser. 