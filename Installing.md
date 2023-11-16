## Linux
### Install Python Requirements
```
sudo apt install python3-pip
pip install -r requirements.txt
```
### MariaDB
#### Install MariaDB on linux with apt
```
sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xcbcb082a1bb943db
sudo add-apt-repository 'deb http://ftp.osuosl.org/pub/mariadb/repo/5.5/ubuntuprecise main'
sudo apt-get update
sudo apt-get install mariadb-server
```
#### Create user 'pm' and grant permissions
Login to mysql as root

```
sudo mysql -u root
```
Create User
```
CREATE USER 'pm'@localhost IDENTIFIED BY 'password';
```
Grant privileges
```
GRANT ALL PRIVILEGES ON *.* TO 'pm'@localhost IDENTIFIED BY 'password';
```

## Windows
### Install Python Requirements
```
pip install -r requirements.txt
```

### MariaDB
#### Install
Follow [these instructions](https://www.mariadbtutorial.com/getting-started/install-mariadb/) to install MariaDB on Windows
#### Create user and grant privileges
Navigate to MariaDB bin directory
```
C:\Program Files\MariaDB\bin
```
Login as root with the password you chose while installation
```
mysql.exe -u root -p
```
Create user
```
CREATE USER 'pm'@localhost IDENTIFIED BY 'password';
```
Grant privileges
```
GRANT ALL PRIVILEGES ON *.* TO 'pm'@localhost IDENTIFIED BY 'password';
```