### 1. Instalação dos repositórios do zabbix

* `wget https://repo.zabbix.com/zabbix/6.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.2-4%2Bubuntu22.04_all.deb`

* `dpkg -i zabbix-release_6.2-4+ubuntu22.04_all.deb`

* `apt update`

### 2. Instalação do Zabbix Server, front end, agent e mysql server

* `apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent mysql-server -y`

### 3. Criar base de dados do zabbix

* `mysql -uroot -p` (Define senha do Banco)

* `mysql> create database zabbix character set utf8mb4 collate utf8mb4_bin;`

* `mysql> create user zabbix@localhost identified by 'SENHADEFINIDA';`

* `mysql> grant all privileges on zabbix.* to zabbix@localhost;` (Garantindo privilégios)

* `mysql> set global log_bin_trust_function_creators = 1;`

* `mysql> quit;`

### 4. Importando no Host do servidor Zabbix o schema e dados iniciais.

* `zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix` (Costuma demorar um pouco)

### 5. Desabilitar log_bin_trust_function_creators

* `mysql -uroot -p` (colocar a senha)

* `mysql> set global log_bin_trust_function_creators = 0;`

* `mysql> quit;`

### 6. Configurar o Banco de dados para o servidor Zabbix

* `vi /etc/zabbix/zabbix_server.conf`

> `DBPassword=password`  (Descomenta a linha e insere a senha definida, no arquivo de configuração)

### 7. Iniciando os serviços do Zabbix Server e Agent

* `systemctl restart zabbix-server zabbix-agent apache2`

* `systemctl enable zabbix-server zabbix-agent apache2`

### 8. Abrindo o Zabbix na página web

`http://ENDEREÇOIP/zabbix`

> Por padrão o usuário é "Admin" e senha "zabbix"