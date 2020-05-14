# How to install ripple-alpha-core with binary packages

## Ubuntu
Required Version:
 * Ubuntu 18.04

### 1, Install GPG key
```# wget -qO - https://repo.ripplealpha.com/Release.key | sudo apt-key add -```
### 2, Add APT repository on your system
```
# echo "deb http://repo.ripplealpha.com/ bionic main" >> /etc/apt/sources.list.d/ripplealpha.list
# apt update
```
### 3, Install/Upgrade ripple-alpha-core
```# apt install ripplealpha-core```

If you've already installed older virsion of ripple-alpha-core and desire to upgrade to the latest one, run the following comannd.  
```# apt upgrade ripplealpha-core```

To enable automatic upgrade, run the following commant.  
```# ln -s /opt/ripple-alpha/etc/auto-upgrade-ripplealpha /etc/cron.d/```

### 4, Set symbolic link 
```
# sudo mkdir -p /etc/opt/ripple-alpha/
# sudo ln -s /opt/ripple-alpha/bin/ripple-alpha-core /usr/local/bin/ripple-alpha-core
# sudo ln -s /opt/ripple-alpha/etc/ripple-alpha-core.cfg /etc/opt/ripple-alpha/
# sudo ln -s /opt/ripple-alpha/etc/validators.txt /etc/opt/ripple-alpha/
```

## Fedora/Amazon Linux or other RPM based distributions
Required Version:
 * Fedora31
 * Amazon Linux 2

NOTE: If you hope to install Ripplealpha on CentOS 7 or earlier, you need to upgrade`glibc`to the version of 2.25 or higher.
### 1, Install YUM repository  on your system
```# yum install -y https://repo.ripplealpha.com/RPM/noarch/Ripplealpha-1-0.noarch.rpm```
### 2, Install ripple-alpha-core
```# yum install -y Ripplealpha-Core-1.1-1.x86_64```
### 3, Upgrade ripple-alpha-core-1.1-1
If you've already installed older virsion of ripple-alpha-core and desire to upgrade to the latest one, run the following comannd.
```# yum upgrade -y Ripplealpha-Core-1.1-1.x86_64```

### 4, Set symbolic link 
```
# sudo mkdir -p /etc/opt/ripple-alpha/
# sudo ln -s /opt/ripple-alpha/bin/ripple-alpha-core /usr/local/bin/ripple-alpha-core
# sudo ln -s /opt/ripple-alpha/etc/ripple-alpha-core.cfg /etc/opt/ripple-alpha/
# sudo ln -s /opt/ripple-alpha/etc/validators.txt /etc/opt/ripple-alpha/
```

