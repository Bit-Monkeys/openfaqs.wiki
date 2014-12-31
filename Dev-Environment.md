# OpenFaqs dev server 

1) Debian 7 Wheezy 

2) Enable Backports 

```bash 
vim /etc/apt/sources.list 
# Add This Line 
deb http://http.debian.net/debian wheezy-backports main
# Save File 
apt-get update 
```

3) Install MySQL 

`apt-get install mysql-server`

4) Install Apache 

`apt-get install apache2`

5) Install Django and Python DB Bindings 

`apt-get -t wheezy-backports install python-django python-mysqldb` 

6) Install Git 

`apt-get install git`

7) Clone Repo 

`git clone git@github.com:levlaz/openfaqs.git`