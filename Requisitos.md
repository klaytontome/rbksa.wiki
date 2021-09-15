# PHP > 7.2.5

Fonte: https://marcelosena.com/instalando-php-7-4-no-debian-10-debian-9-e-derivados/

`apt -y install lsb-release apt-transport-https ca-certificates`

`wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg`

`echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list`

`apt update`

`apt install php7.4`

`apt-get install php7.4-{bcmath,bz2,intl,gd,mbstring,mysql,zip}`

***

# Banco de Dados
MariaDB >= 8.x

`apt install software-properties-common gnupg2`

`apt upgrade`

`apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xF1656F24C74CD1D8`

`add-apt-repository "deb [arch=amd64] http://mariadb.mirror.liquidtelecom.com/repo/10.5/debian $(lsb_release -cs) main"`

`apt update`

`apt install mariadb-server mariadb-client`

`mysql_secure_installation`

alguns
`systemctl status mariadb`

`mysql -u root -p`

`mysqladmin version`