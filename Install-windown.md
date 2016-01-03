Xampp 5.6.14 on win10 64

install mongodb


install redis


install php-reids


     download: php_redis-2.2.5-5.6-ts-vc11-x64
     Copy: php_redis.dll 
     Parse to : C:/xampp/php/ext
     php.ini add extension=php_redis.dll



install php-mongodb


     download: php_mongo-1.6.11-5.6-ts-vc11-x86
     Copy: php_mongo.dll 
     Parse to : C:/xampp/php/ext
     php.ini add extension=php_mongo.dll



run


     terminal 1: C:\mongodb\bin\mongod.exe
     terminal 2: C:\mongodb\bin\mongo.exe
