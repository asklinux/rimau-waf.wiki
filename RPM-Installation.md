Installation using RPM Packaging for rimau-waf-1.3 on CENTOS 7 min installer

**Run bash script to install EPEL repos **

wget http://centos.tunnelbiz.com/centos/download/setup-ius.sh

wget http://centos.tunnelbiz.com/centos/rimau-waf-1-3.noarch.rpm

chmod +x setup-ius.sh

./setup-ius.sh


yum install php70u php70u-fpm php70u-sqlite sqlite php70u-sqlite3 httpd mod_security policycoreutils-python

rpm -ivh rimau-waf-1-3.noarch.rpm

systemctl start php-fmp

systemctl start rimauwaf


http://xx.xx.xx.xx:90

user : admin
password :admin