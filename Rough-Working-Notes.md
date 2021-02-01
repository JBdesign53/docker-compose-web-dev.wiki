## Useful links:
* https://www.cloudreach.com/blog/containerize-this-php-apache-mysql-within-docker-containers/
* http://www.inanzzz.com/index.php/post/su76/creating-apache-mysql-and-php-fpm-containers-for-a-web-application-with-docker-compose
* https://github.com/sprintcube/docker-compose-lamp/tree/7.1.x

Remove Hyper-V Virtual Ethernet Adapters
* https://serverfault.com/questions/584316/how-to-delete-hyper-v-virtual-switch-extensions-adapters-from-device-manager

## Todo:
* Change name of repository to flag use of multiple PHP versions
* Update README with new multi-PHP instructions
* Optimise docker layers eg. combine RUN commands. `yum install htop` uses 150 MB!
* Create php.ini file with complete settings
* Install additional PHP modules

## Done:
* Fix PHP 7 and XDebug install error
* Allow different websites to use different versions of PHP
* Remove duplicate calls to activate Apache module
* HTTPS
* Modify httpd.conf and httpd-local.conf to use port 80
* Appears to be using Debian/Ubuntu! Change to use Centos!!!
* Consider Alpine, Centos 7 vs Apache.
* Install nano, htop
* SSH to Docker container
* Use environment variable to set web path. May not be needed.
* Show PHP errors
* Enable x-debug
* Mount web files
* Enable Apache modules eg. rewrite
* Output Apache errors to stdout
* Consider installing MariaDB into a separate container

## Won't do:
* Install PHP 7.1
* Add .htaccess file to prevent access to README.md, docker-compose.yml, /docker/.
* Force HTTP to HTTPS using httpd-local.conf. Maybe.
* Save database info to a volume
* PhpMyAdmin setup

## Docker Compose Commands:
* docker-compose up --build
* docker images

* docker ps
* docker volume ls

* docker container prune
* docker system prune --volumes
* docker system prune -a

* docker exec -it 78fa6ca2532e sh
* docker exec -it 6382c9e3942d bash -l
* docker exec -it centos bash -l

* docker cp centos:/etc/httpd/conf/httpd.conf /out
* docker cp centos:/etc/httpd/conf.d/ssl.conf /out


## MSMTP mail() Testing

* docker exec -it php73 bash -l
* echo "Subject: Hello this is an MSMTP CLI test email" | msmtp jeff.busch@webcentralgroup.com.au -v
* php -r "mail('jeff.busch@webcentralgroup.com.au','Test Mail from PHP CLI','This is a test mail from the PHP CLI, let me know if this works.');"


## HTTPS Issue:

HTTPS IS NOT WORKING ON MY DEV PC. THIS WORKS ON OTHER WINDOWS INSTALLATIONS AND UBUNTU.

FAIL: `https://localhost`

OK: `https://localhost:8443`

I have tried the following but I suspect there is an underlying problem with my OS setup.
* Try deleting the Moby Linux image.
* Check for multiple Hyper-V Virtual Ethernet Adapters in Device Manager.

If an SSL connection 'breaks' (eg. times out, fails to connect, is unresponsive) it may cause all subsequent SSL
connections to timout. The only way around this is to restart the PC.
I don't know how to work out if this situation has arisen.

https://serverfault.com/questions/472390/cant-make-httpd-use-correct-ssl

It appears that httpd-ssl.conf isn't required for port https://localhost:8443 to work. Why???

BUT SSL keys (openssl) must be generated for 8443 to work.

Is port 443 open in firewall, SELinux? Port 8443?