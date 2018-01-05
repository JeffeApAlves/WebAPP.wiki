## Identificação/autorização (LDAP)

Autenticação e politica de acesso

`sudo nano /etc/phpldapadmin/config.php`

editar o arquivo

`sudo nano /etc/apache2/apache2.conf`

colocando no final 'Include /etc/phpmyadmin/apache.conf'

##  Usuário/grupo da aplicação

sudo groupadd --system webapps

sudo useradd --system --gid webapps --shell /bin/bash gtracker

sudo usermod -a -G users gtracker

sudo chown -R gtracker:users /var/www/gtracker/

sudo chmod -R g+w /var/www/gtracker
