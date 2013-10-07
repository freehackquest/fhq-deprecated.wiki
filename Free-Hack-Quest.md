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

# Configure NFS

http://www.opennet.ru/tips/info/2061.shtml

configure NFS-server and NFS-client in Debian Lenny

1. Input data

   * NFS Server: fhq-sshtasks.example.com, IP address: 192.168.0.100
   * NFS Client: fhq.example.com, IP address: 192.168.0.101


2. fhq-sshtasks.example.com

<pre>
root@debian# apt-get install nfs-kernel-server nfs-common portmap
root@debian# mkdir /home/nfs
root@debian# chown www-data:www-data /home/nfs
root@debian# addgroup hackers
root@debian# echo "/home/nfs 192.168.0.101(rw,sync,no_root_squash,no_subtree_check)" >> /etc/exports
root@debian# exportfs -a
root@debian# /etc/init.d/nfs-kernel-server restart
root@debian# touch create_user.sh
root@debian# echo "cd /home/nfs/ && find . -type f -name \"*.sh\" -printf \"chmod +x %p && sh %p && rm %p\" | sh" > create_user.sh

root@debian# crontab -e
   add string:

*/1 * * * * cd /root && ./create_users.sh
</pre>

3. fhq.example.com
<pre>
root@debian# apt-get install nfs-common portmap
root@debian# mkdir /mnt/create_users
root@debian# mount 192.168.0.100:/home/nfs /mnt/create_users
   changing file :
   /var/www/fhq/config/config.php:

   $config['nfs_share'] = "/mnt/create_users";

   nano /etc/fstab
   [...]
   192.168.0.100:/home/nfs /mnt/create_users nfs rw,sync,hard,intr 0 0
</pre>