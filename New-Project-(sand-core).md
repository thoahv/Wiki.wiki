
## 1. Create file conf
  * `cd /etc/apache2/sites-available`
  edit file: fun.local.conf funassets.local.conf funstatic.local
  Terminal:  `sudo a2ensite fun.local.conf funassets.local.conf funstatic.local`
  (a2ensite: a2ensite, a2dissite - enable or disable an apache2 site / virtual host)

## 2. Edit file hosts
* `sudo vim /etc/hosts`
    add line: `127.0.0.1  fun.local sandassets.local funstatic.local funassets.local`
127.0.0.1  fun.local sandassets.local funstatic.local funassets.local## 2. Edit hosts 