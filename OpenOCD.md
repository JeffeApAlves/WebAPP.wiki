# Descrição
******************************************************************

Server para clientes gdb.Rodando na raspberry pi 0, transformando-a em um adapter jtag.
    
É possível configurar a interface de uso. no caso foi configurado de forma a utilizar o GPIOS da própria rb.

### Configuração openocd: 
          
[Manual de configuração](http://esp-idf.readthedocs.io/en/latest/api-guides/jtag-debugging/tips-and-quirks.html#jtag-debugging-tip-openocd-configure-target)

### Configurar a interface para RBPI0

arquivo de configuração da interface se enontra na rasp em 

Editando o arquivo 

`nano /usr/local/share/openocd/scripts/interface/raspberrypi-native.cfg`

Adicionar ou alterar as propriedades:
           
`bcm2835gpio_trst_num 7`

`adapter_khz 20000`
