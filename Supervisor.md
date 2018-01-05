Editar arquivo 

`nano /etc/supervisor/supervisord.conf,`

Excluir comentário da linha 

`files = /etc/supervisor/conf.d/*.conf`

Obs: Um segundo include feito apos essa linha provocou o nao aparecimento dos apps disponiveis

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