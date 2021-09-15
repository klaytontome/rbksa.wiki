Backup Zabbix em produção 4.x

# Primeiro diretório para receber os arquivos

`mkdir /opt/zabbix_backup/`

Fazer o backup do banco de dados completo

`mysqldump -u root -p zabbix > /opt/zabbix_backup/dbzabbix_%Y%m%d_%H%I%S.sql`


***

PV

`apt install pv`

`pv dump.sql.gz | zcat | mysql -u user -ppasswd database`

`mysqldump <parameters> | pv --progress --size 100m > dumpfile.sql`



***

Manutenção

https://elias.praciano.com/2014/03/mysql-use-o-mysqlcheck-para-fazer-manutencao-das-suas-tabelas/

`mysqlcheck -c -u root -p --databases fornecedores`