1. Run the following command to certificates `sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt`
2. Run the following command to generate encryption keys `sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048`
3. Run the following command to create new configuration file `sudo gedit /etc/apache2/conf-available/ssl-params.conf`
4. Update the file as follows:

```
# from https://cipherli.st/
# and https://raymii.org/s/tutorials/Strong_SSL_Security_On_Apache2.html

SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
SSLProtocol All -SSLv2 -SSLv3
SSLHonorCipherOrder On
# Disable preloading HSTS for now.  You can use the commented out header line that includes
# the "preload" directive if you understand the implications.
#Header always set Strict-Transport-Security "max-age=63072000; includeSubdomains; preload"
Header always set Strict-Transport-Security "max-age=63072000; includeSubdomains"
Header always set X-Frame-Options DENY
Header always set X-Content-Type-Options nosniff
# Requires Apache >= 2.4
SSLCompression off 
SSLSessionTickets Off
SSLUseStapling on 
SSLStaplingCache "shmcb:logs/stapling-cache(150000)"

SSLOpenSSLConfCmd DHParameters "/etc/ssl/certs/dhparam.pem"
```

5. Back up the config file 
`sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/default-ssl.conf.bak`
6. Edit the config file `sudo gedit /etc/apache2/sites-available/default-ssl.conf`
7. Add these lines to the top after the VirtualHost tag and edit them to match your certificate parameters: 
``` 
ServerAdmin your_email@example.com
ServerName server_domain_or_IP
```

8. Modify `SSLCertificateFile` and `SSLCertificateKeyFile` to match location of your certificates.
9. Enable necessary modules and load configuration:
```
sudo a2enmod ssl
sudo a2enmod headers
sudo a2ensite default-ssl
sudo a2enconf ssl-params
```
10. Test configuration `sudo apache2ctl configtest`
11. Restart apache web server.
12. Navigate to https://localhost and make sure that your server now supports SSL.