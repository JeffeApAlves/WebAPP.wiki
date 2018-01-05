# 1. Ambiente virtual Python (virtualenvwrapper)

1.1 Instalar a ferramenta de gerenciamento de ambientes Python

`sudo pip install virtualenvwrapper`

1.2. Adiciona o path de repositorios de ambientes

`echo source /usr/local/bin/virtualenvwrapper.sh >> ~/.bashrc`

1.3. Cria repositorio de ambientes

`mkdir ~/.virtualenvs`

1.4 Cria e configura a variavel de ambiente 

`echo 'export WORKON_HOME=$HOME/.virtualenvs' >> ~/.bashrc && . ~/.bashrc`

1.5. Descobre a path da versao que se deseja
    
`which pythonXX-->saida e a path`

1.6 Cria,lista,remove e copia o ambiente

`mkvirtualenv --python=path nameOfEnvironment`

`lsvirtualenv` 
`rmvirtualenv`
`cpvirtualenv`

1. 7.Ativa o ambiente
`workon nome_ambiente`

1.8.Python 2.7 (Qunado necessaŕio)
Selecionar atraves do 
`sudo update-alternatives --config python`

Referencias: 

[Uso virtualenv](https://pt.stackoverflow.com/questions/52/como-usar-o-virtualenv-para-gerenciar-as-depend%C3%AAncias-duma-aplica%C3%A7%C3%A3o-python)

[Uso virtualenv](https://stackoverflow.com/questions/16123459/virtualenvwrapper-and-python-3)

