# SSH Key
## Generate new SSH key
```
ssh-keygen
```

## Copy SSH Key
```
cat ~/.ssh/id_rsa.pub
```

***

# Update Packages
##OS update
```
sudo yum repolist all && sudo yum upgrade && sudo yum update && sudo yum clean all && sudo yum makecache fast
```

## Install Essentials
```
sudo yum install zip unzip net-tools nano vi iptables-services telnet lsof nmap xclip
sudo yum install nodejs npm
```

***

# Others
## Check for Internet connection
```
ping www.google.com
```

## Get your IP address
```
ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'
```

## Firewall
```
iptables -A INPUT -i eth0 -p tcp -m tcp --dport 3306 -j ACCEPT
iptables -A INPUT -i eth0 -p tcp -m tcp --dport 21 -j ACCEPT
```

***

# LAMP
## Apache
```
sudo yum install httpd
```

### Start Apache on boot
```
sudo systemctl start httpd.service
sudo systemctl enable httpd.service
```
Then open your IP address in the browser

## Install MySQL (Maria DB)
```
sudo yum install mariadb-server mariadb
```

### Start MySQL
```
sudo systemctl start mariadb
```

### Setup MySQL
```
sudo mysql_secure_installation
```

### Start MySQL on boot
```
sudo systemctl enable mariadb
```

### Create Databases
```
mysql -u root -p
create database my_db;
exit
```

### MySQL Remote Access
(Optional)
```
sudo nano /etc/my.cnf
```
If it doesnt exist
```
sudo mv /etc/my.cnf /etc/my.bak
sudo cp /usr/share/mysql/my-medium.cnf /etc/my.cnf
service mysql start
```
Comment
```
#skip-networking
#bind-address = <some ip-address>
```

Restart mariadb
```
sudo service mariadb restart
sudo systemctl start mariadb
```
(Required)
```
mysql -u root -p
select User, Host FROM mysql.user;
CREATE USER 'admin'@'localhost' IDENTIFIED BY 'my_password';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
CREATE USER 'admin'@'%' IDENTIFIED BY 'my_password';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%' WITH GRANT OPTION;
```

## PHP
## Add packages
```
sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
```

## Install PHP
```
sudo yum install php56w php56w-opcache yum-plugin-replace php56w-mysqlnd php56-mysqlnd
```

### Check PHP version
```
php -v
```

### Install PHP Depend
```
sudo yum install php56w-bcmath php56w-cli php56w-common php56w-dba php56w-devel php56w-embedded php56w-enchant php56w-fpm php56w-gd php56w-imap php56w-interbase php56w-intl php56w-ldap php56w-mbstring php56w-mcrypt php56w-mssql php56w-odbc php56w-opcache php56w-pdo php56w-pear php56w-pecl-apcu php56w-pecl-apcu-devel php56w-pecl-gearman php56w-pecl-geoip php56w-pecl-igbinary php56w-pecl-igbinary-devel php56w-pecl-imagick php56w-pecl-imagick-devel php56w-pecl-memcache php56w-pecl-memcached php56w-pecl-redis php56w-pecl-xdebug php56w-pgsql php56w-phpdbg php56w-process php56w-pspell php56w-recode php56w-snmp php56w-soap php56w-tidy php56w-xml php56w-xmlrpc
```

***

# Composer
```
cd /tmp
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer.phar
alias composer='/usr/local/bin/composer.phar'
composer --version
```

***

# Git
```
sudo yum install git
sudo ssh-keygen -C "youremail@example.com"
```

***

# Apache Virtual Hosts
## Create Directory
```
sudo mkdir -p /var/www/example.com/public_html
```

## Grant Permission
```
sudo chown -R $USER:$USER /var/www/example.com/public_html
sudo chmod -R 755 /var/www
```

## Create Virtual Host Files
```
sudo mkdir /etc/httpd/sites-available && sudo mkdir /etc/httpd/sites-enabled
sudo nano /etc/httpd/conf/httpd.conf
```
Add the following at the end of the file
```
IncludeOptional sites-enabled/*.conf
```

## Create your website virtual host file
```
sudo nano /etc/httpd/sites-available/example.com.conf
```
Add the following
```
<VirtualHost *:80>
    ServerName www.example.com
    ServerAlias example.com
    DocumentRoot /var/www/example.com/public_html
</VirtualHost>
```

## Enable Virtual Hosts
```
sudo ln -s /etc/httpd/sites-available/example.com.conf /etc/httpd/sites-enabled/example.com.conf
```

## Restart Apache
```
sudo apachectl restart
```

***

# Auto Deployment using Git
## GitHub or BitBucket Connection
Add the SSH to your repo deployment settings (as root and your user)
```
ssh-keygen -C "admin@example.com"
cat ~/.ssh/id_rsa.pub
```
```
sudo ssh-keygen -C "admin@example.com"
sudo cat root/.ssh/id_rsa.pub
```

## Create Folders
```
sudo mkdir -p /var/www/example.com/public_html
cd /var/www/example.com/
```

## Clone project
```
git clone --mirror git@bitbucket.org:USERNAME/REPONAME.git repo
cd repo
GIT_WORK_TREE=/srv/users/serverpilot/apps/APPNAME/public git checkout -f master
```

***

# Resources
- [How To Install Linux, Apache, MySQL, PHP (LAMP) stack On CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
- [Running Composer returns: “Could not open input file: composer.phar”](http://stackoverflow.com/questions/21670709/running-composer-returns-could-not-open-input-file-composer-phar/32963906#32963906)
- [How To Set Up Apache Virtual Hosts on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-centos-7)
- [How to Automatically Deploy a Git Repo from Bitbucket](https://serverpilot.io/community/articles/how-to-automatically-deploy-a-git-repo-from-bitbucket.html)
- [Configuring MariaDB for Remote Client Access](https://mariadb.com/kb/en/mariadb/configuring-mariadb-for-remote-client-access/)
- [How To Set Up a Remote Database to Optimize Site Performance with MySQL](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-remote-database-to-optimize-site-performance-with-mysql)
- [Serverpilot Connect to MySQL Remotely](https://serverpilot.io/community/articles/connect-to-mysql-remotely.html)