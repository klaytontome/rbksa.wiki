Backup Zabbix em produção 4.x

# Diretórios

`mkdir /opt/zabbix_backup/`

Fazer o backup do banco de dados completo

`mysqldump -u root -p zabbix > /opt/zabbix_backup/dbzabbix_%Y%m%d_%H%I%S.sql`


***

PV

`apt install pv`

# The command
pv ./mysql-dump.sql | mysql -u user -p databasename

# pv — for monitoring the progress
# mysql-dump.sql — the file we want to import
# user — the mysql user
# -p - will ask for the mysql password
# databasename — the mysql database where we want to import the file

# To 'zip' added pipe "gunzip"
pv ./mysql-dump.sql.gz | gunzip | mysql -u user -p databasename


`pv dump.sql.gz | zcat | mysql -u user -ppasswd database`

`mysqldump <parameters> | pv --progress --size 100m > dumpfile.sql`

`zcat dbpackfile.sql.gz | pv -cN zcat | mysql -uuser -ppass dbname`



***

Manutenção

https://elias.praciano.com/2014/03/mysql-use-o-mysqlcheck-para-fazer-manutencao-das-suas-tabelas/

`mysqlcheck -c -u root -p --databases fornecedores`