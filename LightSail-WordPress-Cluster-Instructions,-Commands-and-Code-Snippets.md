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

Modify the parameters in the configuration file as per the video and make this change on all three WordPress instances

_Keep in mind that on each node the param wsrep_node_address will be that servers' private ip address_

```
[mysqld]
# Path to Galera library
wsrep_provider=/usr/lib/galera3/libgalera_smm.so

# Cluster connection URL contains IPs of nodes
#If no IP is found, this implies that a new cluster needs to be created,
#in order to do that you need to bootstrap this node
wsrep_cluster_address=gcomm://all_three_private_ips_of_wp_instances_seperated_by_comma

# In order for Galera to work correctly binlog format should be ROW
binlog_format=ROW

# MyISAM storage engine has only experimental support
default_storage_engine=InnoDB

# Slave thread to use
wsrep_slave_threads= 8

wsrep_log_conflicts

# This changes how InnoDB autoincrement locks are managed and is a requirement for Galera
innodb_autoinc_lock_mode=2

# Node Private IP address
wsrep_node_address=ip_of_wp_instance
# Cluster name
wsrep_cluster_name=pxc-cluster

#If wsrep_node_name is not specified,  then system hostname will be used
wsrep_node_name=pxc-cluster-node-1

#pxc_strict_mode allowed values: DISABLED,PERMISSIVE,ENFORCING,MASTER
pxc_strict_mode=ENFORCING

# SST method
wsrep_sst_method=xtrabackup-v2

#Authentication for SST method
wsrep_sst_auth="sstuser:password"
```
### Start your Percona Replication on WP1

`/etc/init.d/mysql bootstrap-pxc`

### Check if the Cluster is running with following commands
```
mysql -u root -p
show status like 'wsrep%';
```

### Start MySQL on WP2 and WP3 instances with this command
 
`/etc/init.d/mysql start`

### Install Nginx, PHP on all three WordPress intances
**Run all the above commands using this single line install command**

`apt-get install -y nginx php7.0 php7.0-curl php7.0-gd php7.0-intl php7.0-mysql php-memcached php7.0-mbstring php7.0-zip php7.0-xml php7.0-mcrypt unzip`

### Install Unison for file replication

`apt-get -y install unison openssh-server`

### Setup SSH between all three servers.
**_run as root and on all three servers_**

ssh-keygen

_Press enter 3 times to accept 3 defaults values (2 blank passwords for the keyfile so it works non-interactively)_

**For each server copy the pub key stored in id_rsa.pub into the authorize_keys file for the other two servers**
_Ensure the entire key copied is on one line (no linebreaks or spaces)_

`cat /root/.ssh/id_rsa.pub`

**Then paste those public keys into the authorized_keys file of the other 2 instances**

`vi /root/.ssh/authorized_keys`

### Authenticate and ssh into each server.
**on WP instance 1, connect to instance 2, and instance 3**
```
ssh ip_of_wp2
ssh ip_of_wp3
```
_type yes for accepting the connection _

**Do the same on instance 2 and instance 3 with corresponding instances**

### Run unison replication on WP1 only

unison /var/www ssh://ip_of_wp2//var/www -owner -group
unison /var/www ssh://ip_of_wp3//var/www -owner -group

### Setup cron for replication
```
crontab -e
* * * * * unison -batch /var/www ssh://ip_of_wp2//var/www &> /dev/null
* * * * * unison -batch /var/www ssh://ip_of_wp3//var/www &> /dev/null
```

# Get wordPress installation files On WP1 ONLY
_**Replace mukesh.me below with your websites domain name**_

```
wget https://wordpress.org/latest.zip -P /var/www/
unzip /var/www/latest.zip -d /var/www/
mv /var/www/wordpress /var/www/mukesh.me
chown www-data:www-data /var/www/mukesh.me -R
rm /var/www/latest.zip
```

### Get the NGINX Configuration files from github repo on all three WP instances
```
git clone https://github.com/mukeshwani/lightsail-wordpress-cluster /root/lightsail-wordpress-cluster/
cp /root/lightsail-wordpress-cluster/etc/nginx/* -R /etc/nginx/
```
**MODIFY THE CONF FILE WTIH THE NEW DOMAIN**

`vi /etc/nginx/sites-available/lightsailwp.cluster.conf`

**Continue with nginx configuration**

```
ln -s /etc/nginx/sites-available/lightsailwp.cluster.conf /etc/nginx/sites-enabled/
mkdir /sites/mukesh.me/cache -p
service nginx restart
```
### Setup Load Balancer
**SSH into the LoadBalancer instance
```
sudo su
add-apt-repository ppa:nginx/stable
apt-get update
apt-get install nginx
```
**Modify the loadbalancer.conf**

`vi /etc/nginx/conf.d/loadbalancer.conf`

**Copy following into the file**






# Uncomment ssl_certificate lines in both plaes, uncomment the listen lines in all places. Uncomment the return 301 line as well
service nginx restart

# installatin of wp begins now

create database wpdb;
grant all privileges on wpdb.* to wpuser@localhost identified by '$TGWREGQ$T#$TGRG#$TRAGAG';

# Install wordpress from the domain.
https://mukesh.me


# Diable cron on the nodes and just turn on for node 1

vi /var/www/mukesh.me/wp-config.php

define('WP_DISABLE_CRON', true);
if (strpos($_SERVER['HTTP_X_FORWARDED_PROTO'], 'https') !== false) {
 $_SERVER['HTTPS']='on';
}

crontab -e
* * * * * wget https://mukesh.me:9443/wp-cron.php?doing_cron &> /dev/null
