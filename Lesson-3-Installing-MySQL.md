1. Install the following packages `mysql-server`, if prompted, set the password to `baconbacon`
2. Install the following packages `libapache2-mod-auth-mysql` `php7.0-mysql` `phpmyadmin`
3. Edit the following file `/etc/php/7.0/apache2/php.ini` and uncomment `;extension=php_mysqli.dll` to make it look like `extension=php_mysqli.dll`
4. Restart Apache web server.
5. Navigate to `php_test.php` page and check if mysql extension is enabled.