1. Install the following packages on your system.
`php7.0`
`libapache2-mod-php7.0`

2. Restart Apache web server.
3. Create new file in your web server root and name it `php_test.php`
4. Edit the file and add the following code:
```
<?
php phpinfo(); 
?>
```
5. In your browser, navigate to http://localhost/php_test.php