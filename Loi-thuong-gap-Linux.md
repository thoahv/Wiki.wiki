## 1. Restart apache2: 
* Phai su dung sudo: `sudo service apahce2 restart`* 

## 2.  Icon Boostrap Fireofox,.. error: 
  sudo vim /etc/apache2/ports.conf
   add like: 

      <IfModule mod_headers.c>
       <FilesMatch "\.(eot|otf|tt[cf]|woff)$">
        Header set Access-Control-Allow-Origin "*"
      </FilesMatch>
      </IfModule>
    terminal : sudo service apache2 restart


## 3.  Canvas loi url image Access-Control-Allow-Origin
  sudo vim /etc/apache2/ports.conf
   add like: 

      <IfModule mod_setenvif.c>
    <IfModule mod_headers.c>
        <FilesMatch "\.(cur|gif|ico|jpe?g|png|svgz?|webp)$">
            SetEnvIf Origin ":" IS_CORS
            Header set Access-Control-Allow-Origin "*" env=IS_CORS
        </FilesMatch>
    </IfModule>
</IfModule>
