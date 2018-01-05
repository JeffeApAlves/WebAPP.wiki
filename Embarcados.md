# 21. ESP32

O toolchain possui um gdb client que pode ser usado com o OpenOCD para debug.

## Instalação e configuração do toolchains

### 1. Instalação do SDK esp-idf
1. Clonar o repositório oficial e os submodulos

[Repositório](https://github.com/espressif/esp-idf)

2. Adicionar no ,bashrc a variável de ambiente IDF_PATH apontando para o bin do repositório clonado 

`export PATH=$PATH:$HOME/esp/xtensa-esp32-elf/bin`

`export IDF_PATH=~/esp/esp-idf`

[Manual de instalação e configuração](http://esp-idf.readthedocs.io/en/latest/get-started/)
        
[Configuração toolchain](https://esp-idf.readthedocs.io/en/v2.0/linux-setup.html)    
