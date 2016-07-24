NGINX can be configured to work with the Perfect Server FastCGI program!  Let's work with an example:

1. Create a top-level directory for your application:

    ```
    mkdir /var/www/my_app/
    cd /var/www/my_app/
    ```
1. Create some directories for Perfect Server to work with:

    ```
    mkdir PerfectLibraries/
    mkdir webroot/
    ```
1. Copy the compiled [Tap Tracker example][1] (see its read-me) into your application's directory:

    ```
    cp /usr/src/perfect/Examples/Tap\ Tracker/TapTrackerServer.so PerfectLibraries/
    cp /usr/src/perfect/Examples/Tap\ Tracker/TapTracker.mustache webroot/
    ```
1. Configure NGINX for your application:

    ```
    cat << EOF > /etc/nginx/conf.d/my_app.conf
    server {
        listen 80;
        server_name my-hostname.tld;
        root /var/www/my_app/webroot;
        location / {
            try_files $uri $uri.mustache;
            include fastcgi.conf;
            fastcgi_pass unix:/var/www/my_app/perfect.fastcgi.sock;
          }
      }
    EOF
    ```
1. Restart NGINX or instruct it to reload its configuration:

    ```
    service nginx restart
    ```
1. Start the Perfect Server FastCGI program (it needs to've been `make install`ed):

    ```
    perfectserverfcgi
    ```
1. And now you should be able to visit your application:  
http://my-hostname.tld/TapTracker

[1]: https://github.com/PerfectlySoft/Perfect/tree/release-1.0/Examples/Tap%20Tracker