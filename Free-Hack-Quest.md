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
root@debian:~# mysql -u root -p -h localhost < fhq.github.temp/sql/init_database_freehackquest.sql
</pre>



