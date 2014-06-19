## 1. Restart apache2: 
* Phai su dung sudo: `sudo service apahce2 restart`* 

## 2.  Restart apache2: 
* Error icon boostrap Firefox,..
  sudo vim /etc/apache2/sport.conf
   add like: 

      <IfModule mod_headers.c>
       <FilesMatch "\.(eot|otf|tt[cf]|woff)$">
        Header set Access-Control-Allow-Origin "*"
      </FilesMatch>
      </IfModule>
