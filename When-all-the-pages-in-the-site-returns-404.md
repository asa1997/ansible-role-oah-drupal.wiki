Solution - Enable necessary .htaccess overrides

1. Open `/etc/apache2/sites-enabled/000-default.conf`
2. Add the following lines into the file
   
         <Directory /var/www/html>
           AllowOverride All
         </Directory>
3. Save the file and restart apache using `sudo service restart apache2`


