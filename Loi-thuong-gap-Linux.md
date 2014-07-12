## 1. Restart apache2: 
* Phai su dung sudo: `sudo service apahce2 restart`* 

## 2.  Icon Boostrap Fireofox,.. error: 
  sudo vim /etc/apache2/sports.conf
   add like: 

      <IfModule mod_headers.c>
       <FilesMatch "\.(eot|otf|tt[cf]|woff)$">
        Header set Access-Control-Allow-Origin "*"
      </FilesMatch>
      </IfModule>
    terminal : sudo service apache2 restart