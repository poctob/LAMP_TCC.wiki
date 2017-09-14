1. Install the following packages `mysql-server`, if prompted, set the password to `baconbacon`
2. Install the following packages `libapache2-mod-auth-mysql` `php7.0-mysql` `phpmyadmin`
3. Edit the following file `/etc/php/7.0/apache2/php.ini` and uncomment `;extension=php_mysqli.dll` to make it look like `extension=php_mysqli.dll`
4. Restart Apache web server.
5. Navigate to `php_test.php` page and check if mysql extension is enabled.
6. Edit `/etc/apache2/apache2.conf` and add the phpmyadmin config to the file:
`Include /etc/phpmyadmin/apache.conf`
7. Restart Apache web server.
8. Navigate to http://localhost/phpmyadmin
9. Download MySQL workbench for appropriate OS https://dev.mysql.com/downloads/workbench/
