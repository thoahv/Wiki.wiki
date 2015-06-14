1. Eclipse
  * Download Latest Eclipse 4.3.2 Kepler for Linux: http://www.eclipse.org/downloads/
  * Double-Click on Archive and Extract Eclipse into /tmp
  * Relocating Eclipse (terminal)
    `sudo su
     mv /tmp/eclipse /opt`
  * Starting Eclipse from Terminal
  Making a Symlink
   `ln -s /opt/eclipse/eclipse /usr/local/bin/eclipse`
       After you can Start Eclipse JSE from Terminal simply with:
  ` eclipse`
  * Install PHP Development Tools (PDT)
   Help->Install New Software 
   choose: Kepler - http://download.eclipse.org/releases/kepler -> PHP Development Tools (PDT)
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