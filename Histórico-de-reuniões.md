16/01 - Reunião no SESC Santos, levantamento inicial dos requisitos. Definição do layout inicial do Robô.
* Robô do tamanho de um bicho de pelúcia
* Movimentação apenas dos braços, e cabeça
* Cabeça demonstrando emoções
* Um tablet no corpo do robô seria responsável pela interação com a criança e comandaria o robô

12/03 - Reunião no SESC Santos, definição da parte de Hardware envolvendo Arduino.
* Arduino Uno inicialmente
* Comunicação como tablet via: Módulo Bluetooth HC-05
* Expressão facial através de matriz de LEDs: max7219 (2x, 1 para cada olho e 2x para a boca)
* Movimentação dos braços através de servos (a definir modelo)

16/04 - Reunião no SESC Santos, às 14h - Integração da face com os servos motores via Bluetooth
* Matriz de Led da face feita, integração com os servos motores dos braços e comunicação via Bluetooth (HC-06) testados com sucesso
* Definido como meta para 2016 que o Robô será usado como um "fantoche", recebendo informações (audio, video e controle da face e braços) de um programa desktop ou mobile via Wi-Fi para um tablet do robô que ira receber os comandos e enviar via Bluetooh para o Arduino.
* Lista de componentes utilizados:
  * 1x Arduino Uno
  * 5x Matriz de Leds max7219
  * 1x Módulo Bluetooth HC-06
  * 2x Servos 9g SG-90

11/06 - Reunião no SESC Santos, às 14h - Decisão de criar um Shield para o Arduino
* Shield iniciado para diminuir as conexões dos componentes com "jumpers", utilizando o módulo HC-06.
* Iniciadas tentativas de utilização do módulo Wifi ESP-8266
* Iniciadas confecção de esqueleto em acrílico

09/07 - Reunião no SESC Santos, às 14h - Montagem do esqueleto
* Shield utilizando wifi já confeccionado e testado
* Esqueleto em acrílico montado com os braços, e utilizando 4 servos 9g SG-90
* Tentativa de montagem da cabeça ao esqueleto fracassada

20/08 - Reunião no Crie Aqui, às 14h
* Instalação de base de MDF no do esqueleto em acrílico
* Introdução às máquinas de impressão 3D e corte à laser
* Decisão de fabricar um novo esqueleto em MDF cortado à laser

27/08 - Reunião no Crie Aqui, às 14h
* Corte e montagem das peças do esqueleto em MDF

17/09/2016 - Reunião no SESC, às 14h
* Impressão 3D de parte do braço do robô
* Testes do robô montado com esqueleto de MDF
* Testes da interface de controle local e remeta desenvolvida em html
* Testes de interação entre jogos desenvolvidos em Android e o corpo do robô