******************************************************************
# 12. Daphne
******************************************************************

    13.1 Instalacao:
        pip install daphne

******************************************************************
# 13. Nginx
******************************************************************

    13.1 Instalacao:
            sudo aptitude install nginx

    coletar do projeto os arquivos estaticos para que o nginx possa servi-lo
        python manage.py collectstatic

    Configuracao nginx
        sudo nano /etc/nginx/sites-available/gtracker.conf
        Colocar um link simbolico em sites-enable para rodar o site 

    Usando o arquivo ja existente
        sudo nano /lib/systemd/system/nginx.service

    Script de inicialização
        sudo nano /var/www/gTracker/gtracker_start.sh

    ?????
    Recarregar o servicos
        sudo systemctl daemon-reload

******************************************************************
# 15. Gerenciamento de servicos
******************************************************************

    Para visualizar o nome da
    sudo aptitude install python-dev
    pip install setproctitle


    15.1 utilitario visualizar servicos  
    http://www.bosontreinamentos.com.br/linux/16-inicializacao-init-runlevels-init-d-inittab-e-telinit-linux/
    apt-get install sysv-rc-conf
    sysv-rc-conf

    15.2 Verifica o status de um servico
        sudo service postgresql status/start/stop/restart

    15.5 servicos
        ps axf

******************************************************************
# 16. Verificação de portas 
******************************************************************

    16.1. Verifica quais portas estão escutando
        netstat -atp tcp | grep -i "listen"


    16.2 lista  quem esta usando a porta
        sudo fuser 80/tcp

    16.3 Verifica as portas
        sudo nmap 192.168.42.1

    16.4
        ss -tnlp 

******************************************************************
# 17. Usuario/grupo da aplicação
******************************************************************

    sudo groupadd --system webapps
    sudo useradd --system --gid webapps --shell /bin/bash gtracker
    sudo usermod -a -G users gtracker
    sudo chown -R gtracker:users /var/www/gtracker/
    sudo chmod -R g+w /var/www/gtracker

******************************************************************
# 18. gunicorn ou uwsgi

******************************************************************

    pip install gunicorn

    Criação do script de incialização da WebAPP

    sudo nano /var/www/gtracker/app_start.sh

    kill -HUP sudo kill -HUP `cat /tmp/web_django.pid`

Referencias:
    http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/
    http://tutos.readthedocs.io/en/latest/source/ndg.html
    http://pythonclub.com.br/configurando-um-servidor-de-producao-para-aplicacoes-python.html
    http://docs.gunicorn.org/en/latest/run.html
    https://www.youtube.com/watch?v=G1U6rQa8x1s
    http://uwsgi-docs.readthedocs.io/en/latest/Nginx.html

******************************************************************
******************************************************************
# 23. SUMO

    23.1 tools
    Adionar a variavel de ambiente SUMO_HOME = path do sumo

    23.2    Tools
    osmBuild.py - executa o netconver e o polyconvert
    osmGet - download do map
    sumo-gui execução a simulação com o modo gráfico habilitado
    sumo simulação sem o modo gráfico
    netconvert converte mapas(osm,...) para o formato sumo
    polyconvert converte os poligonos do mapa para o formato sumo
    netedt -  editor de net.xml (formato sumo)

******************************************************************

******************************************************************
# 25. Rede
******************************************************************

    23.1 Teste de DNS
    namebench

    23.2 Sniffer
    wireshark
  
    23.3 Ports
        Verificar o arquivo /etc/hosts

        192.168.42.1:15672                                                  web Adm RabbitMQ
        192.168.42.1:1883                                                   MQTT
        192.168.42.1:3000                                                   ntopng
        192.168.42.1:8000                                                   gtracker.com
        192.168.42.1:8020           /var/www/gtracker/run/daphne.sock       Daphne
        192.168.42.1:8010           /var/www/gtracker/run/gtracker.sock     uwsgi
        192.168.42.1:5432                                                   gtracker-data
        192.168.42.1/phpldapadmin/                                          Adm LDAP


