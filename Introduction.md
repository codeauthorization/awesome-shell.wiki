First, you should have a connectable service.

Then type the following bash to install ssr service

you need a machine which linux version is centos6 

```bash
yum -y install wget

wget -N --no-check-certificate https://raw.githubusercontent.com/codeauthorization/awesome-shell/master/ssr.sh

chmod u+x ssr.sh

./ssr.sh
```

You could use the following shell to make your ssr service faster.
```bash
wget -N --no-check-certificate https://raw.githubusercontent.com/codeauthorization/awesome-shell/master/bbr.sh

chmod u+x bbr.sh

./bbr.sh
```