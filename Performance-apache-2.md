

I. Install Apache + Event MPM + FastCGI + PHP5-FPM on Ubuntu 14.04

         sudo apt-get install apache2-mpm-event libapache2-mod-fastcgi
         sudo a2dismod mpm_prefork php5
         sudo a2enmod mpm_event actions fastcgi
         sudo a2enmod rewrite
         sudo apt-get install php5-fpm php5-cli php5-curl

Create a cgi-bin for FastCGI Processes	

    sudo mkdir --parents /var/www/cgi-bin

The following needs to go into an Apache configuration file; e.g. /etc/apache2/apache2.conf (at the bottom)

	<IfModule fastcgi_module>
	# Add a new action that points to a virtual (non-existent) handler.
	# I will repeat, NON-EXISTENT. This is a virtual (non-existent) handler.
	# i.e. `/fastcgi.php5-fpm` does not exist, that's OK :-)
	# The name of our handler is decided here. Let's call it `fastcgi-php5-fpm`.
	# See also <http://httpd.apache.org/docs/current/mod/mod_actions.html#action>
	 
	Action fastcgi-php5-fpm /fastcgi.php5-fpm virtual
	 
	# Now let's add an alias mapping that gives meaning to our virtual handler.
	# This forwards requests hitting our virtual (non-existent) handler;
	# sending them to FastCGI; which is yet another virtual handler.
	# I repeat, NON-EXISTENT. This is a virtual handler that does not exist.
	# i.e. `/var/www/cgi-bin/fastcgi.php5-fpm` does not exist, that's OK :-)
	# See also <http://httpd.apache.org/docs/current/mod/mod_alias.html#alias>
	 
	Alias /fastcgi.php5-fpm /var/www/cgi-bin/fastcgi.php5-fpm
	 
	# Now, let's setup FastCGI so it works w/ our virtual handler and PHP5-FPM.
	# See also <http://www.fastcgi.com/mod_fastcgi/docs/mod_fastcgi.html#FastCgiExternalServer>
	 
	FastCgiExternalServer /var/www/cgi-bin/fastcgi.php5-fpm -socket /var/run/php5-fpm.sock -idle-timeout 900 -pass-header Authorization -pass-header Range
	 
	# Associate our handler with PHP files; including PHAR files.
	 
	AddHandler fastcgi-php5-fpm php phar
	 
	# Now let's configure security-related options in our CGI bin.
	 
	<Directory /var/www/cgi-bin>
	AllowOverride none
	Options FollowSymLinks
	<IfModule authz_core_module>
	# Only when redirected internally by FastCGI.
	Require env REDIRECT_STATUS
	Options +ExecCGI
	</IfModule>
	</Directory>
	</IfModule>

Then enable the new configuration and mods:

	sudo service php5-fpm restart
	sudo service apache2 restart

Check that the MPM is set to event on Ubuntu 14.04. This should display “event”.

	a2query -M


Apache Performance Tuning
Next we will focus on what is in the tag element “mpm_event_module” in our Apache configuration file; e.g. /etc/apache2/apache2.conf

	# event MPM
	# MaxRequestWorkers: number of connections that can be served in parallel
	# StartServers: initial number of server processes to start
	# MinSpareThreads: minimum number of worker threads which are kept spare
	# MaxSpareThreads: maximum number of worker threads which are kept spare
	# ThreadsPerChild: constant number of worker threads in each server process
	# MaxRequestWorkers: maximum number of worker threads
	# MaxRequestsPerChild: maximum number of requests a server process serves
	 
	<IfModule mpm_event_module>
	Timeout 300
	 
	StartServers 2
	ThreadLimit 64
	ThreadsPerChild 64
	MaxConnectionsPerChild 10000
	 
	MinSpareThreads 20
	MaxSpareThreads 85
	ServerLimit 8
	MaxRequestWorkers 512 # AKA MaxClients
	 
	KeepAlive On
	MaxKeepAliveRequests 50
	KeepAliveTimeout 4
	</IfModule>




II. Config Gzip 


Installation
Mod_deflate is included and enabled in the default Apache installation on Ubuntu 14.04
Check:

	apachectl -t -D DUMP_MODULES | grep deflate
Edit:

	vi /etc/apache2/mods-enabled/deflate.conf
	<IfModule mod_deflate.c>
		<IfModule mod_filter.c>
		        # these are known to be safe with MSIE 6
		        AddOutputFilterByType DEFLATE text/html text/plain text/xml

		        # everything else may cause problems with MSIE 6
		        AddOutputFilterByType DEFLATE text/css text/css text/javascript
		        AddOutputFilterByType DEFLATE application/x-javascript application/javascript application/ecmascript
		        AddOutputFilterByType DEFLATE application/rss+xml
		        AddOutputFilterByType DEFLATE application/xml
	       	 </IfModule>
	</IfModule>
Restart:

	sudo service php5-fpm restart
	sudo service apache2 restart

Source: 

http://flo.livezon.com/2015/08/install-apache-event-mpm-fastcgi-php5-fpm-on-ubuntu-14-04/
http://askubuntu.com/questions/524770/apache-enable-worker-mpm