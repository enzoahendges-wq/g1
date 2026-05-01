1. Saídas = LED amarelo 1, LED verde 1, LED vermelho 1, LED intensidade baixa, LED intensidade média, LED intensidade alta.
Entradas = Potenciômetro 1, potenciômetro 2, botão.


2. Botão = para dar início a um novo ciclo
Potenciômetro 1 = definir o tempo de execução do processo
Potenciômetro 2 = ajustar a intensidade do processo
LED amarelo = indicar quando o processo está em execução
LED verde = indicar que o ciclo foi finalizado
LED vermelho = indicar que o sistema está parado
LED intensidade 1 = indicar que a intensidade é baixa
LED intensidade 2 = indicar que a intensidade é média
LED intensidade 3 = indicar que a intensidade é alta

3. Quando o botão foi pressionado, um novo ciclo deve começar, sendo seu tempo definido de acordo com o potenciômetro 1 (exemplo: potenciômetro definido como 1023, o tempo é 10 segundos), e sua intensidade definida conforme o potenciômetro 2 (exemplo: potenciômetro definido como 1023, a intensidade é alta). Enquanto o processo estiver em execução, o LED amarelo deve estar aceso e o restante dos LEDS apagados, se o ciclo finalizar, deve acender o LED verde e apagar os demais, e enquanto o sistema estiver parado, deve-se ligar o LED vermelho e desligar os demais. Também, os LEDs de intensidade devem ser definidos da seguinte forma: intensidade baixa: se o potenciômetro for menor que 400, acende 1 LED,  intensidade média: se o potenciômetro for maior que 401 e menor que 700, acendem 2 LEDs, intensidade alta: se o potenciômetro for maior que 701, ascendem 3 LEDs.


4.
if botao == 1:
	iniciar ciclo


if p1 < 265:
  ligar 1 LED de intensidade
if p1 > 266 e p1 < 700:
  ligar 2 LEDs de intensidade
if p1 > 701:
  ligar 3 LEDs de intensidade
	
if p2 < 400:
	ligar 1 LED de intensidade
if p2 > 401 e < 700:
	ligar 2 LEDs de intensidade
if p2 > 701:
	ligar 3 LEDs de intensidade



if ciclo == parado:
	ligar LED vermelho
	desligar LED amarelo
	desligar LED verde
if ciclo == em andamento:
	ligar LED amarelo
	desligar LED verde
	desligar LED vermelho
if ciclo == finalizado:
	ligar LED verde
	desligar LED amarelo
	desligar LED vermelho


https://www.tinkercad.com/things/9DVwchl33Nz-exquisite-bruticus?sharecode=IXvRiKDEFYREGCO_PBGAf59o4c53E0vjabMsa0fqlRU
