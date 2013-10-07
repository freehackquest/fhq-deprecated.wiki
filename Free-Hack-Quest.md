I am used Debian server.

# Configure Apache:

***
<pre>
root@debian:~# mkdir /var/www/fhq
root@debian:~# echo "

&lt;VirtualHost *:80>
        Options -Indexes
        DocumentRoot /var/www/fhq
        ServerName fhq.yourserver.com
        ErrorLog /var/log/apache2/fhq-error_log
        CustomLog /var/log/apache2/fhq-access_log common
        &lt;Directory /var/www/fhq/conf>
                Order deny,allow
                Deny from all
        &lt;/Directory>
&lt;/VirtualHost>
" >> /etc/apache2/sites-available/default
</pre>

# Configure MySQL

***

look script ../sql/init_database_freehackquest.sql
<pre>
root@debian:~# git clone https://github.com/sea-kg/fhq fhq.github.temp
root@debian:~# mysql -u root -p -h localhost &lt; fhq.github.temp/sql/init_database_freehackquest.sql
</pre>

# Configure PHP

***
<pre>
root@debian# apt-get install php5 php-pear
root@debian# pear install Mail-1.2.0
root@debian# pear install Net_SMTP

root@debian# mkdir /var/www/fhq
root@debian# mkdir /var/www/fhq/config
root@debian# mkdir /var/www/fhq/files
root@debian# chmod +r /var/www/fhq/config
root@debian# chown 777 /var/www/fhq/files
root@debian# chmod 777 /var/www/fhq/files

copy file from https://github.com/sea-kg/fhq/blob/master/php/fhq/config/config.php
to /var/www/fhq/config/config.php

copy file from https://github.com/sea-kg/fhq/blob/master/update_sources/run_update.sh
to /root/run_update.sh

root@debian# chmod +x /root/run_update.sh
root@debian# apt-get install git-core
root@debian# ./run_update.sh
</pre>
