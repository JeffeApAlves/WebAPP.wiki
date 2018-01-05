# 3. Instalacao ferramenta de adm do banco de dados(Postgres)

    3.1 Configuração

    sudo nano ~/.virtualenvs/gTracker/lib/python3.5/site-packages/pgadmin4/config.py

    3.2 Rodando a ferramenta de gerenciamento 
    python ../env/lib/python3.6/site-packages/pgadmin4/pgAdmin4.py

# 4. Banco de dados (postgres)

    4.1 Verificar banco
        psql -h HOST -U USUARIODOBANCO -W
        SELECT version();

    4.1 Configuracao do ip  e porta do servifor 
        sudo nano /etc/postgresql/9.6/main/postgresql.conf

    4.2. Configuracao forma de acesso dos usuarios
        sudo nano /etc/postgresql/9.6/main/pg_hba.conf

    4.3 Criacao de usuario banco de dados

        psql -h 192.168.42.1 -U postgres -W

        CREATE USER nomedousuario SUPERUSER INHERIT CREATEDB CREATEROLE;
        ALTER USER my_user_name with password 'my_secure_password';
        ALTER USER nomedousuario PASSWORD 'senha';

    4.4 nano /var/log/postgresql/postgresql-9.6-main.log

