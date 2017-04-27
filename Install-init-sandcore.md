1. apt-get install PACKAGENAME
2. apt-cache search PACKAGENAME
CENTOS
   sudo setsebool -P httpd_can_network_connect=1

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
    sudo apt-get install php5-json ( for json response )
    sudo apt-get install php5-gd (resize image)
    sudo apt-get install mongodb-server
    sudo apt-get install redis-server
    sudo apt-get install sendmail
    sudo apt-get install git
    sudo apt-get install php5-curl
    sudo apt-get install vim
    php5-mcrypt


## with ubuntu 13.10 upgrade from 13.04 
we have some changed from 2.2 to 2.4
when u upgraded apache 2.2 to 2.4 , all *.ini files has changed , so we need reconfig all *.ini file
- all config files in `/etc/php5/conf.d` 

        cd /etc/php5/conf.d

then( this dir need `redis.ini` and `mongo.ini`, if they doesn't exit , lets use this command for make new file)

        sudo touch redis.ini
        sudo touch mongo.ini

in `redis.ini` add this line `extension=redis.so` 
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


## with apache 2.4
add this line `Require all granted` into all vhost files , at `/etc/apache2/sites-available`
 - insert into <Document></Document>

# 3. Config PHP
goto `/etc/php5/conf.d/php.ini` then add this line into php.ini
    `short_open_tag=On` - php short tag that's allow you use  `<?` tag , ultil full tag `<?php`
if not eixtst: sudo cp /etc/php5/cli/php.int /etc/php5/conf.d/php.ini

# 4. Config vhost fun.local
add `fun.local` (copy from `/fun/misc/fun.local` to `/etc/apache2/sites-available`)
    a2ensite fun.local
add "127.0.0.1 fun.local" to /etc/hosts -> 
    `sudo service network-manager restart` -"not yes test.."(Mr.hoang: restart networking)
then restart apache-service
    `sudo service apache2 restart`

# 5. Install php modules/extensions/driver

 https://github.com/mongodb/mongo-php-driver
 goto `mongo-php-driver`
   CENTOS :git submodule update --init
    phpize
    ./configure
    make
    sudo make install

    sudo gedit /etc/php5/conf.d/php.ini 
    ### add 2 line
    extension=mongo.so
    extension=redis.so

or

   sudo pecl install mongo


   Centos


    sudo yum install php-pear
    sudo yum install php56-devel
    sudo yum install gcc
    sudo yum install openssl-devel
    sudo pecl install mongodb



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
    ./configure
    make
    make test
    make install

or (redis)


    - sudo apt-add-repository -y ppa:ondrej/php
    - sudo apt-get update
    - sudo apt-get install php-redis

Centos


    yum --enablerepo=epel -y install php-pecl-redis
    OR 
    yum --enablerepo=epel -y install php56w-pecl-redis
   
  
# 8. Setup mongoDB custom version
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
    sudo apt-get update
    sudo apt-get install mongodb-org
    apt-get install mongodb-org=2.6.0 mongodb-org-server=2.6.0 mongodb-org-shell=2.6.0 mongodb-org-mongos=2.6.0 mongodb-org-tools=2.6.0

    sudo service mongod start

# 9 . Sample vhost file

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



# 9 . Sample vhost file
    
    terminal: cd /etc/apache2/sites-available/
    Create file: example.local.conf
    like as:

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


      terminal: sudo a2ensite example.local.conf
      Edit file hosts
      terminal: sudo vim /etc/hosts
      add line: 127.0.0.1 example.local
      terminal: sudo service apache2 restart

#10 . Install PhpFirebug & Firebug (FireFox)
Download http://www.firephp.org/DownloadRelease/FirePHPLibrary-FirePHPCore-0.3.2
copy forder 'FirePHPCore' to '/var/www/fun/library'


2. System/var/www/fun/misc$ ./thoa-minifier.sh

 * PHP GD ( process image) 
3. Process minify js
 * Install : NodeJs and https://github.com/mishoo/UglifyJS2
   Create file: /var/www/fun/thoa-minifier.sh

    
         #!/bin/bash
         export core=/var/www/sand-core
         export app=/var/www/fun
         export output=$app/assets/js/all.js
         export input="$core/assets/js/jquery.js
         $core/assets/js/3rdparty/swfobject.js
         $core/assets/bootstrap-3.0.0/dist/js/bootstrap.min.js 
         $core/assets/js/3rdparty/typeahead.js/typeahead.js 
         $core/assets/js/plugins/jquery.nicescroll.js"
         echo '' > tmp
         echo "uglifyjs $input -o $output" >> tmp 
         sed ':a;N;$!ba;s/\n/ /g' tmp > uglify-minifier.sh
         chmod 777 uglify-minifier.sh
         ./uglify-minifier.sh
          rm tmp
          if [ "$1" != "-d" ]; then
          rm uglify-minifier.sh
          fi
          echo "Successful. Output file is $output"
          exit;

   Terminal run: /var/www/fun/misc$ ./thoa-minifier.sh
* minify CSS : https://github.com/fmarcia/UglifyCSS
         Nhu tren Thay doi dong:   echo "uglifyjs $input -o $output" >> tmp  thanh: echo "uglifycss --max-line-len n $input > $output" >> tmp 



       FIX ERR: sudo ln -s /usr/bin/nodejs /usr/bin/node


4. Login google

    install: sudo apt-get install php5-curl


5.http://kvz.io/blog/2009/01/09/create-daemons-in-php/


#11 . Lỗi

    Failed to fetch http://security.ubuntu.com/ubuntu/pool/main/m/mysql-5.5/mysql-common_5.5.3

    sudo do-release-upgrade
    Lỗi không chạy Job 
    
    Enable pcntl và chạy câu lện job bằng terminal để xem log


