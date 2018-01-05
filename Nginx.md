# Instalacao:

1. Instalar o pacote nginx

`sudo aptitude install nginx`

2. Coletar do projeto os arquivos estáticos para que o nginx possa servi-lo

`python manage.py collectstatic`

3. Configuração nginx

`sudo nano /etc/nginx/sites-available/gtracker.conf`

4. Colocar um link simbólico em sites-enable para rodar o site 

Usando o arquivo já existente

`sudo nano /lib/systemd/system/nginx.service`

5. Script de inicialização

`sudo nano /var/www/gTracker/gtracker_start.sh`

6. Recarregar o servicos

`sudo systemctl daemon-reload`