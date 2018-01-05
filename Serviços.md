# Instalação do Supervisor

`sudo apt-get install supervisor`

# Configuração 

Editar arquivo 

`nano /etc/supervisor/supervisord.conf,`

Excluir comentário da linha 

`files = /etc/supervisor/conf.d/*.conf`

Obs: Um segundo include feito após essa linha provocou o não aparecimento dos apps disponíveis

Criar o arquivo de  Configuração 

`sudo nano  /etc/supervisor/conf.d/<nome_app>.conf`

`sudo nano  /etc/supervisor/conf.d/daphne.conf`

Verifica os arquivos conf e start com as novas configurações

`sudo supervisorctl reread`

`sudo supervisorctl update`

Comando possíveis

`sudo supervisorctl <cmd> <nome_do_processo> 

Onde

nome_do_process: nome do processo criado

cmd: Possíveis => status | stop | start | restart`

# Gerenciador de serviços

[Inicilizando serviços](http://www.bosontreinamentos.com.br/linux/16-inicializacao-init-runlevels-init-d-inittab-e-telinit-linux/)

Para visualizar o nome do serviço instalar da

`sudo aptitude install python-dev`

`pip install setproctitle`


15.1 utilitário visualizar servicos  

Verifica o status de um serviço

`sudo service postgresql status/start/stop/restart`

Lista servicos

`ps axf`