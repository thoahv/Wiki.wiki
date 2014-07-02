1. apt-get install PACKAGENAME
2. apt-cache search PACKAGENAME


# 1. install OS software

    apache2,
    php5,
    php5-dev,
    mongodb-server,
    redis-server,
    php5-pear (php-pear),
    apache2-lib-modphp,
    php5-gd,
`
http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/

## with ubuntu 13.04 + we need commands

    sudo apt-get install apache2
    sudo apt-get install libapache2-mod-php5

    sudo apt-get install php5
    sudo apt-get install php5-dev
    sudo apt-get install php-pear
    sudo apt-get install php5-mongo
    sudo apt-get install php5-json 

## with ubuntu 13.10 upgrade from 13.04 
we have some changed from 2.2 to 2.4
when u upgraded apache 2.2 to 2.4 , all *.ini files has changed , so we need reconfig all *.ini file
- all config files in `/etc/php5/conf.d` then( this dir need `redis.ini` and `mongo.ini`, if they doesn't exit , lets use this command for make new file `sudo touch redis.ini` - `sudo touch mongo.ini`

in `redis.ini` add this line `extension=redis.so` - and
in `mongo.ini` add there lines

    extension=mongo.so
    mongo.auto_reconnect = true
    mongo.allow_persistent = On
    mongo.max_persistent = -1
    mongo.max_connections = -1
    ;mongo.default_host = www.example.com
    mongo.default_port = 42
    mongo.chunk_size = 1024
    mongo.cmd = "$"


# 2. Config apache
goto `/etc/apache2/mods-available`
enable mods with commands

    sudo a2enmod rewrite
    sudo a2enmod headers

# 3. Config PHP
goto `/etc/php5/cli/php.ini` then add this line into php.ini
    `short_open_tag=On` - php short tag that's allow you use  `<?` tag , ultil full tag `<?php`

# 4. Config vhost fun.local
add `fun.local` (copy from `/fun/misc/fun.local` to `/etc/apache2/sites-available`)
    a2ensite fun.local
add "127.0.0.1 fun.local" to /etc/hosts -> 
    `sudo service network-manager restart` -"not yes test.."(Mr.hoang: restart networking)
then restart apache-service
    `sudo service apache2 restart`

# 5. Install mongo-php-driver

    git clone https://github.com/mongodb/mongo-php-driver.git
    (goto foder: mongo-php-driver)
     
    phpize
    ./configure
    make
    sudo make install

    enable extension in /etc/php5/conf.d/php.ini by adding
    extension=mongo.so
    extension=redis.so

# 6.Install github for Ubuntu

In commands line type this
    `sudo apt-get install git`

# 7. Install redis extension -> https://github.com/nicolasff/phpredis
clone phpredis to everywhere that's shortest file_location you got then go to that location.
In phpredis location type some command for building source to php extension ( .so filetype)
##another way to install redis server

`git clone https://github.com/nicolasff/phpredis`
 goto `phpredis folder`
 type commands

    phpize
    ./configuration
    make
    make test
    make install
  
# 8. Setup mongoDB custom version
   
 http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/

    sudo service mongod start

# 9 . Sample vhost file

    <VirtualHost *:80>
    ServerName fun.local
    DocumentRoot /var/www/fun/public
    <Directory />
         Options            FollowSymLinks
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>


    <Directory "/var/www/fun/public">
         Options            Indexes  FollowSymLinks
         AllowOverride None
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
         Require all granted
    </Directory>
    AccessFileName     .htaccess
    SetEnv CODENAME fun
    SetEnv LANGUAGE vn
    SetEnv k c65ff8694e5bad1c1a805f5aac721bdf    
    </VirtualHost>

     


    <VirtualHost *:80>
    ServerName inventory.local
    DocumentRoot /home/steve/Code/git/fun/public
    <Directory />
         Options            FollowSymLinks
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    <Directory "/home/steve/Code/git/fun/public">
         Options            Indexes  FollowSymLinks
         AllowOverride None
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    AccessFileName     .htaccess
    SetEnv CODENAME fun
    SetEnv SITE inventory
    SetEnv LAYOUT inventory
    SetENV ROUTES inventory
    SetENV PERMISSIONS inventory
    SetENV DEFINES inventory
    SetENV DATABASE inventory
    SetEnv LANGUAGE en
    </VirtualHost>

#10 . Install PhpFirebug & Firebug (FireFox)


    pear channel-discover pear.firephp.org
    pear install firephp/FirePHPCore
