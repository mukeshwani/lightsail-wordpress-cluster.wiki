# Welcome to the lightsail-wordpress-cluster wiki!
## Instructions, commands and code snippets to use and follow along the Video Tutorial on YouTube.
## Create Four LightSail Ubuntu Servers with the appropriate sizing. Name Three instances WP1, WP2, WP3, and name 4th instance LoadBalancer
## 
## Open Ports 443 and 9443 (on LoadBalancer and WP1 in the LightSail Instance networking section)

## Run all commands with root (sudo su)
### Run following on each of the 3 WordPress instances
`ufw allow 80,443,9443,3306,4444,4567,4568/tcp;`

### Percona for MySQL installation on all three WordPress instances
`wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb`

`dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb`

`apt-get update`

`apt-get upgrade`

`apt-get install percona-xtradb-cluster-57`

### Mysql Replication setup. Use the password setup during Percona Installation
`mysql -u root -p`

### Create Replication user on all three WordPress Instances. 
### Following statements will be run in the mysql cli
`CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'password';`

`GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO 'sstuser'@'localhost';`

`FLUSH PRIVILEGES;`

exit out of mysql cli

`quit`

`service mysql stop`

On WP1, customize the Percona cluster configuration file

`vi /etc/mysql/percona-xtradb-cluster.conf.d/wsrep.cnf`

`/etc/init.d/mysql bootstrap-pxc`
`mysql -u root -p`
`show status like 'wsrep%';`
`node 2: /etc/init.d/mysql start`

###
apt-get install nginx
apt-get install php7.0
apt-get install php7.0-curl 
apt-get install php7.0-gd 
apt-get install php7.0-intl 
apt-get install php7.0-mysql 
apt-get install php-memcached
apt-get install php7.0-mbstring
apt-get install php7.0-zip
apt-get install php7.0-xml
apt-get install php7.0-mcrypt
apt-get install unzip
###

apt-get install -y nginx php7.0 php7.0-curl php7.0-gd php7.0-intl php7.0-mysql php-memcached php7.0-mbstring php7.0-zip php7.0-xml php7.0-mcrypt unzip

apt-get -y install unison openssh-server

#run as root and on all three servers
ssh-keygen

#For each server copy the pub key 
cat /root/.ssh/id_rsa.pub

#Then paste those public keys into the authorized_keys file of the other 2 nodes:    ######sudo adduser ubuntu www-data
vi /root/.ssh/authorized_keys

# Authenticate and ssh into each server.
ssh ip_of_wp2
ssh ip_of_wp3

# Do the same on wp2 and wp3 to other servers

### Run unison replication on WP 1 only

unison /var/www ssh://ip_of_wp2//var/www -owner -group
unison /var/www ssh://ip_of_wp3//var/www -owner -group

crontab -e
* * * * * unison -batch /var/www ssh://ip_of_wp2//var/www &> /dev/null
* * * * * unison -batch /var/www ssh://ip_of_wp3//var/www &> /dev/null

# Get wordPress installation files On WP 1 ONLY

wget https://wordpress.org/latest.zip -P /var/www/
unzip /var/www/latest.zip -d /var/www/
mv /var/www/wordpress /var/www/mukesh.me
chown www-data:www-data /var/www/mukesh.me -R
rm /var/www/latest.zip

# Get the NGINX Configuration files. ## DO THIS ON EACH NODE
git clone https://github.com/mukeshwani/lightsail-wordpress-cluster /root/lightsail-wordpress-cluster/
cp /root/lightsail-wordpress-cluster/etc/nginx/* -R /etc/nginx/

## MODIFY THE CONF FILE WTIH THE NEW DOMAIN.

ln -s /etc/nginx/sites-available/lightsailwp.cluster.conf /etc/nginx/sites-enabled/
mkdir /sites/mukesh.me/cache -p
service nginx restart

#Create another new instance on Lightsail for Load Balance. Alternative option is to use the Lightsail loadbalancer. 
# Open port 443
# SSH into it, 
sudo su
add-apt-repository ppa:nginx/stable
apt-get update
apt-get install nginx

vi /etc/nginx/conf.d/loadbalancer.conf
