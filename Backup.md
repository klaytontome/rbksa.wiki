Preparar o Backup Zabbix em produção 4.x

Primeiro diretório para receber os arquivos

`mkdir /opt/zabbix_backup/`

Fazer o backup do banco de dados completo

`mysqldump -u root -p zabbix > /opt/zabbix_backup/dbzabbix_%Y%m%d_%H%I%S.sql`
