    sudo apt-get update
    sudo apt-get install phpmyadmin
    sudo apt-get install mysql-server
    sudo apt-get install php5-mysql
    sudo apt-get install mysql-workbench



    mysql Connect workbench
    mysql> CREATE USER 'monty'@'localhost' IDENTIFIED BY 'some_pass';
    mysql> GRANT ALL PRIVILEGES ON *.* TO 'monty'@'localhost'
    ->     WITH GRANT OPTION;
    mysql> CREATE USER 'monty'@'%' IDENTIFIED BY 'some_pass';
    mysql> GRANT ALL PRIVILEGES ON *.* TO 'monty'@'%'
    ->     WITH GRANT OPTION;

    Ubuntu 12.04
    sudo apt-get install libapache2-mod-php5 php5 php-pear php5-xcache

