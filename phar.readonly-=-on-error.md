To turn off php.readonly

1. open /etc/php/7.x/cli/php.ini
2. Add the following lines into it
   
        [Phar]
        phar.readonly = Off
        
        phar.require_hash = Off
3. Save