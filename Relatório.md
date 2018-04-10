# Smart Medicine Box

<p align="justify">
O projeto "Smart Medicine Box" (SMB) relatado neste documento foi desenvolvido como forma de avaliação para a disciplina de Computação Física ministrada pelo professor Radames Juliano Halmeman e continuará a ser aperfeiçoado após a conclusão da mesma pois será reaproveitado como parte do projeto de iniciação ciência orientado pelo professor Marco Aurélio Graciotto Silva, intitulado "Introdução à Computação com Internet das Coisas". O termo Internet das Coisas (IoT) basicamente  refere-se a uma rede de objetos físicos, veículos, prédios entre outras  que possuem tecnologia embarcada, sensores e conexão com rede capaz de coletar e transmitir dados. O objetivo desse projeto é justamente desenvolver um dispositivo com capacidade básica de processamento e de se comunicar, ou seja enviar e receber informações a outros dispositivos, além de possuir algum tipo de sensor de fenômenos físicos, como velocidade, luz, calor, eletromagnetismo, radiação, etc, um dispositivo com essas características é conhecido como "Objeto Inteligente" no contexto de IoT.
Espera-se que as instruções descritas neste documento possibilitem que outras pessoas também sejam capazes de desenvolver esse projeto com facilidade criando assim sua própria <b>Smart Medicine Box</b>. A SMB é uma proposta para contrapor um dos maiores problemas enfrentados por idosos que fazem uso de grandes quantidades de medicação controlada, que é manter o controle dos horários e de quais medicamentes devem ser administrados. A SMB serve basicamente como uma caixa de remédios cujo objetivo é auxiliar idosos a gerenciar essa rotina. Na SMB existem leds acoplados a cada um dos compartimentos, que separam os medicamentos a serem tomados de acordo com os dias da semana e o turno. A aplicação carregada no microcontrolador utiliza um sensor Real Time Clock (RTC) para ter acesso a dados sincronizados e em tempo real referentes a data presente, este dado é utilizado pela aplicação para saber o horário exato de disparar o alertar sonoro para que o idoso saiba que está na hora de tomar a medicação. Este alerta é emitido por um componente chamado Buzzer. Juntamente ao aviso sonoro, um led referente a posição do compartimento onde encontra-se o medicamento correto é acesso para que o idoso não se confunda. Junto a caixa existem dois botões, o botão esquerdo serve como interrupção manual do alerta, que também pode cessar automaticamente após um certo período de tempo sem resposta. Quando pressionado com o alerta desativado o botão esquerdo faz com que o led do compartimento referente a última medicação ingerida seja acendido. Já o botão direito, quando pressionado, acende o compartimento referente a próxima medicação que deve ser ingerida. Esta é a primeira parte do projeto, novas funções serão implementadas futuramente.
</p>

## Ambiente de Desenvolvimento
* Linguagem de Programação C (Arduino)
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* [Autodesk Circuits](circuits.io/)



## Componentes Físicos

### 1x Arduíno Mega 2560 + Cabo USB;

<img src="http://lghttp.57222.nexcesscdn.net/803B362/magento/media/catalog/product/cache/1/image/650x/040ec09b1e35df139433887a97daa66f/a/r/arduino_mega_2560_-_compat_vel_cabo.jpg" width="300" height="300">

<p align="justify">
O Arduino Mega 2560 é uma placa de microcontrolador baseada no ATmega2560. Ele possui 54 pinos de entradas/saídas digitais, 16 entradas analógicas,4 UARTs (portas seriais de hardware), um oscilador de cristal de 16 MHz, uma conexão USB, uma entrada de alimentação, uma conexão ICSP e um botão de reset. O código fonte do nosso projeto é carregado neste microcontrolador que age como "cérebro" do nosso projeto, gerenciando as entradas e saídas dos componentes, sensores e atuadores conectados a ele de forma prover a interação com o usuário .
</p>

### 1x Protoboard 830 furos;

<img src="https://http2.mlstatic.com/protoboard-830-furos-D_NQ_NP_19150-MLB20166551113_092014-O.jpg"  width="300" height="300">

<p align="justify">
A protoboard é uma placa com furos e conexões condutoras para montagem de circuitos elétricos experimentais. A grande vantagem da protoboard na montagem de circuitos eletrônicos é a facilidade de inserção de componentes, uma vez que não necessita soldagem tornando desncessário o uso de placas de cobre na fase inicial do projeto. Utilizamos a protoboard para montar o circuito e conectar os componentes do projeto ao arduíno. 
</p>

### 1x Caixa de Remédios;

<img src="http://www.lojadoavo.com.br/Assets/Produtos/SuperZoom/porta%20comprimido%20dia%20%20e%20noite%20sanremo_635966732998487556.jpg"  width="300" height="300">

<p align="justify">
Uma caixa de remédio feita de plástico com abertura vertical e 14 compartimentos internos que representam os dias da semana e o turno do dia. Foram feitos furos na caixa para que os leds pudessem ser inseridos e a mesma foi anexada a estrutura da protoboard.
</p>

### 2x Botões Táteis;

<img src="https://http2.mlstatic.com/D_Q_NP_650233-MLB26273588364_112017-Q.jpg"  width="300" height="300">

<p align="justify">
Um botão tátil é ideal para testes em protoboards e é utilizado principalmente para enviar comando para entradas digitais de microcontroladores. Este projeto conta com dois botões tatéis utilizados para possibilitar que o usuário visualize sua agenda de medicação e interrompa o alerta sonoro.
</p>

### 1x Buzzer (5V);

<img src="http://lghttp.57222.nexcesscdn.net/803B362/magento/media/catalog/product/cache/1/image/650x/040ec09b1e35df139433887a97daa66f/b/u/buzzer_5v.jpg"  width="300" height="300">

<p align="justify">
Buzzer é um componente de geração de ruídos sonoros a partir da excitação elétrica de componentes eletromecânicos ou piezoelétricos. As principais aplicações dos buzzers são em alarmes, relógios despertadores, computadores, campainhas, brinquedos e sistemas automatizados. Quando utilizados em sistemas programados, o buzzer é capaz de gerar melodias a partir da alteração de sua frequência de trabalho. Em nosso sistema o buzzer é utilizado como forma de emitir um alerta referente ao horário correto do idoso medicar-se.
</p>

### 1x RTC 1302; 

<img src="http://img.dxcdn.com/productimages/sku_417961_1.jpg"  width="300" height="300">

<p align="justify">
Um relógio de tempo real (RTC ) é um relógio de computador que mantém o controle do tempo presente. Embora o termo freqüentemente refira-se a dispositivos em computadores pessoais, servidores e sistemas embarcados, os RTCs estão presentes na quase totalidade dos dispositivos eletrônicos que precisam manter um controle preciso do tempo. RTCs frequentemente possuem uma fonte de energia alternativa, de forma que podem continuar a contagem do tempo enquanto a fonte de energia principal está desligada ou indisponível. Este componente é essencial para que o nosso sistema mantenha-se sincronizado com o horário em tempo real, sem ele seria inviável implementar o agendamento dos alertas. 
</p>

### 14x Led Verde;

<img src="https://www.roboshop.com.tr/image/cache/catalog/Urunler/Komponent/LED/5mm/yesil-led-800x800.jpg"  width="300" height="300">

<p align="justify">
O diodo emissor de luz, também conhecido pela sigla em inglês LED (Light Emitting Diode), é usado para a emissão de luz em locais e instrumentos onde se torna mais conveniente a sua utilização no lugar de uma lâmpada. Especialmente utilizado em produtos de microeletrônica como sinalizador de avisos. Seu consumo de energia é significativamente menor do que alternativadas de iluminação similares. Neste projeto os leds verdes encontram-se dispostos sob os compartimentos da caixa e são utilizados para indicar o compartimento da medicação correta. 
</p>

### 14x Resistores (300Ω) e 2x Resistores (10KΩ);

<img src="http://ses-store.com/admin/productimages/Resistor%20300%20Ohm%20%200.25W/300OHM.jpg"  width="300" height="300">
<img src="https://cdn.shopify.com/s/files/1/1490/5112/products/02711126_00_eca1f399-7195-4948-bae9-e7212907833d_grande.jpg?v=1478045084"  width="300" height="300">

<p align="justify">
Resistor é um componente elétrico muito utilizado em eletrônica, ora com a finalidade de transformar energia elétrica em energia térmica por meio do efeito joule, ora com a finalidade de limitar a corrente elétrica em um circuito. Os resistores deste projeto foram utilizados para evitar que os leds e botões fossem danificados devido a alta carga elétrica, a resistência provida por esses componentes reduz essa carga previnindo que esses componentes queimem.
</p>


### Jumpers;

<img src="http://www.persystence.com.br/wp-content/uploads/2015/12/VUPN7079.jpg"  width="300" height="300">

<p align="justify">
Jumper é um pequeno condutor utilizado para conectar dois pontos de um circuito eletrônico. São geralmente utilizados para configurar placas de circuitos, como placas-mãe de computadores. Foram utilizados em nosso sistema tanto para conduzir energia para os componentes quanto para receber e enviar comandos para os mesmos.
</p>
 
## Arquitetura do Circuito

[SMR Circuits](https://circuits.io/circuits/5868294-caixa-de-remedio)

<img src="https://imgur.com/xETw6gs.jpg"  width="900" height="350">

<p align="justify">
A arquitetura do projeto é separada entre os 14 LEDs, os 2 botões, o RTC e o buzzer.
Os LEDs foram divididos em dois grupos, os LEDs que acendem após 12h (ledM) e os LEDs que acendem antes das 12h (ledN), distribuídos entre os pinos 14 à 20 para os ledM e 9 à 13 mais os pinos 4 e 5 par os ledN. Os botões fora conectados nos pinos 2 e 36. A entrada de 5V do buzzer foi conectada no pino 3. O RTC utiliza os pinos 6, 7 e 8 para o seu clock, data e reset, respectivamente. Para cada LED temos um resistor de 300Ω ligado em sua perna de aterramento. Os botões foram ligados em pull-up com resistores de 10KΩ. O RTC foi conectado na alimentação 5V e aterrado. O buzzer também foi aterrado.
</p>

## Código
```C
struct alarme
{
  int diaS;
  int hora;
  int minuto;
};
typedef struct alarme Alarme;
```

```C
 void setup()
{
  Serial.begin(9600);
  // Informacoes iniciais de data e hora
  // Apos setar as informacoes, comente a linha abaixo
  // (segundos, minutos, hora, dia da semana, dia do mes, mes, ano)
  //myRTC.setDS1302Time(30, 38, 15, 7, 7, 4, 2018);

  //configurando os pinos dos LEDs
  pinMode(ledM1, OUTPUT);
  pinMode(ledM2, OUTPUT);
  pinMode(ledM3, OUTPUT);
  pinMode(ledM4, OUTPUT);
  pinMode(ledM5, OUTPUT);
  pinMode(ledM6, OUTPUT);
  pinMode(ledM7, OUTPUT);
  pinMode(ledN1, OUTPUT);
  pinMode(ledN2, OUTPUT);
  pinMode(ledN3, OUTPUT);
  pinMode(ledN4, OUTPUT);
  pinMode(ledN5, OUTPUT);
  pinMode(ledN6, OUTPUT);
  pinMode(ledN7, OUTPUT);

  //configurando os pinos dos botoes
  pinMode(button1, INPUT);
  pinMode(button2, INPUT);

  //configurando o pino do buzzer
  pinMode(buzzer, OUTPUT);
}
```
```C
void loop()
{
  // Le as informacoes do RTC
  myRTC.updateTime();

  // Imprime as informacoes no serial monitor
  Serial.print("Data : ");
  // Chama a funcao que imprime o dia da semana
  imprime_dia_da_semana(myRTC.dayofweek);
  Serial.print(", ");
  Serial.print(myRTC.dayofmonth);
  Serial.print("/");
  Serial.print(myRTC.month);
  Serial.print("/");
  Serial.print(myRTC.year);
  Serial.print("  ");
  Serial.print("Hora : ");
  // Adiciona um 0 caso o valor da hora seja <10
  if (myRTC.hours < 10)
  {
    Serial.print("0");
  }
  Serial.print(myRTC.hours);
  Serial.print(":");
  // Adiciona um 0 caso o valor dos minutos seja <10
  if (myRTC.minutes < 10)
  {
    Serial.print("0");
  }
  Serial.print(myRTC.minutes);
  Serial.print(":");
  // Adiciona um 0 caso o valor dos segundos seja <10
  if (myRTC.seconds < 10)
  {
    Serial.print("0");
  }
  Serial.println(myRTC.seconds);

  delay(1000);

  //desliga todos os LEDs
  digitalWrite(ledM1, LOW);
  digitalWrite(ledM2, LOW);
  digitalWrite(ledM3, LOW);
  digitalWrite(ledM4, LOW);
  digitalWrite(ledM5, LOW);
  digitalWrite(ledM6, LOW);
  digitalWrite(ledM7, LOW);
  digitalWrite(ledN1, LOW);
  digitalWrite(ledN2, LOW);
  digitalWrite(ledN3, LOW);
  digitalWrite(ledN4, LOW);
  digitalWrite(ledN5, LOW);
  digitalWrite(ledN6, LOW);
  digitalWrite(ledN7, LOW);

  //Vetores dos alarmes
  Alarme m[7];
  Alarme n[7];

  //alarme domingo de manha
  m[0].diaS = 1;
  m[0].hora = 10;
  m[0].minuto = 30;

  //alarme domingo de noite
  n[0].diaS = 1;
  n[0].hora = 23;
  n[0].minuto = 13;

  //alarme segunda de manha
  m[1].diaS = 2;
  m[1].hora = 10;
  m[1].minuto = 50;

  //alarme segunda de noite
  n[1].diaS = 2;
  n[1].hora = 22;
  n[1].minuto = 59;

  //alarme terca de manha
  m[2].diaS = 3;
  m[2].hora = 10;
  m[2].minuto = 30;

  //alarme terca de noite
  n[2].diaS = 3;
  n[2].hora = 19;
  n[2].minuto = 30;

  //alarme quarta de manha
  m[3].diaS = 4;
  m[3].hora = 10;
  m[3].minuto = 30;

  //alarme quarta de noite
  n[3].diaS = 4;
  n[3].hora = 19;
  n[3].minuto = 30;

  //alarme quinta de manha
  m[4].diaS = 5;
  m[4].hora = 10;
  m[4].minuto = 30;

  //alarme quinta de noite
  n[4].diaS = 5;
  n[4].hora = 19;
  n[4].minuto = 30;

  //alarme sexta de manha
  m[5].diaS = 6;
  m[5].hora = 10;
  m[5].minuto = 30;

  //alarme sexta de noite
  n[5].diaS = 6;
  n[5].hora = 19;
  n[5].minuto = 30;

  //alarme sabado de manha
  m[6].diaS = 7;
  m[6].hora = 10;
  m[6].minuto = 30;

  //alarme sabado de noite
  n[6].diaS = 7;
  n[6].hora = 19;
  n[6].minuto = 30;

  //variavel auxiliar para controle dos vetores
  auxD = myRTC.dayofweek - 1;
  if (auxD < 0) {
    auxD = 6;
  }

  //verifica se algum alarme deve ser acionado
  if (myRTC.hours > 12) {
    if ((myRTC.dayofweek == n[auxD].diaS) && (myRTC.hours == n[auxD].hora) && (myRTC.minutes == n[auxD].minuto) && (myRTC.seconds <= 5)) {
      flagA = 1; //flag indicando que um alarme deve ser acionado
    }
  } else {
    if ((myRTC.dayofweek == m[auxD].diaS) && (myRTC.hours == m[auxD].hora) && (myRTC.minutes == m[auxD].minuto) && (myRTC.seconds <= 5)) {
      flagA = 1;
    }
  }
```
### Condicionais para mostrar último remédio tomado

```C
 //le o estado do botao 1 
  bState2 = digitalRead(button2);

  //se o botao 1 for pressionado acende o LED do ultimo remedio tomado
  if (bState1 == HIGH) {
    if (myRTC.hours > 12) {
      if (n[auxD].hora < myRTC.hours) {
        acendeLED(n[auxD].diaS, n[auxD].hora);
      } else if (n[auxD].hora == myRTC.hours) {
        if (n[auxD].minuto < myRTC.minutes) {
          acendeLED(n[auxD].diaS, n[auxD].hora);
        } else if (n[auxD].minuto >= myRTC.minutes) {
          acendeLED(m[auxD].diaS, m[auxD].hora);
        }
      } else if (n[auxD].hora > myRTC.hours) {
        acendeLED(m[auxD].diaS, m[auxD].hora);
      }
    } else {
      if (m[auxD].hora < myRTC.hours) {
        acendeLED(m[auxD].diaS, m[auxD].hora);
      } else if (m[auxD].hora == myRTC.hours) {
        if (m[auxD].minuto < myRTC.minutes) {
          acendeLED(m[auxD].diaS, m[auxD].hora);
        } else if (m[auxD].minuto >= myRTC.minutes) {
          auxD -= 1;
          if (auxD < 0) {
            auxD = 6;
          }
          acendeLED(n[auxD].diaS, n[auxD].hora);

        }
      } else if (m[auxD].hora > myRTC.hours) {
        auxD -= 1;
        if (auxD < 0) {
          auxD = 6;
        }
        acendeLED(n[auxD].diaS, n[auxD].hora);
      }
    }
  }
```
### Condicionais para mostrar próximo remédio a ser tomado
```C
 //le o estado do botao 2
  bState2 = digitalRead(button2);

//se o botao 2 for pressionado acendo o LED do proximo remedio a ser tomado
  if (bState2 == HIGH) {
    if (myRTC.hours > 12) {
      if (n[auxD].hora > myRTC.hours) {
        acendeLED(n[auxD].diaS, n[auxD].hora);
      } else if (n[auxD].hora == myRTC.hours) {
        if (n[auxD].minuto > myRTC.minutes) {
          acendeLED(n[auxD].diaS, n[auxD].hora);
        } else if (n[auxD].minuto <= myRTC.minutes) {
          auxD += 1;
          if (auxD > 6) {
            auxD = 0;
          }
          acendeLED(m[auxD].diaS, m[auxD].hora);
        }
      } else if (n[auxD].hora < myRTC.hours) {
        auxD += 1;
        if (auxD > 6) {
          auxD = 0;
        }
        acendeLED(m[auxD].diaS, m[auxD].hora);
      }
    } else {
      if (m[auxD].hora > myRTC.hours) {
        acendeLED(m[auxD].diaS, m[auxD].hora);
      } else if (m[auxD].hora == myRTC.hours) {
        if (m[auxD].minuto > myRTC.minutes) {
          acendeLED(m[auxD].diaS, m[auxD].hora);
        } else if (m[auxD].minuto <= myRTC.minutes) {
          acendeLED(n[auxD].diaS, n[auxD].hora);
        }
      } else if (m[auxD].hora < myRTC.hours) {
        acendeLED(n[auxD].diaS, n[auxD].hora);
      }
    }
  }
```

```C
void imprime_dia_da_semana(int dia)
{
  switch (dia)
  {
    case 1:
      Serial.print("Domingo");
      break;
    case 2:
      Serial.print("Segunda");
      break;
    case 3:
      Serial.print("Terca");
      break;
    case 4:
      Serial.print("Quarta");
      break;
    case 5:
      Serial.print("Quinta");
      break;
    case 6:
      Serial.print("Sexta");
      break;
    case 7:
      Serial.print("Sabado");
      break;
  }
}
```

### Função Gerenciadora dos Leds

```C
void acendeLED(int dia, int hora) {
  switch (dia)
  {
    case 1:
      if (hora < 12) {
        digitalWrite(ledM7, HIGH);
      } else if (hora > 11) {
        digitalWrite(ledN7, HIGH);
      }
      break;
    case 2:
      if (hora < 12) {
        digitalWrite(ledM1, HIGH);
      } else if (hora > 11) {
        digitalWrite(ledN1, HIGH);
      }
      break;
    case 3:
      if (hora < 12) {
        digitalWrite(ledM2, HIGH);
      } else if (hora > 11) {
        digitalWrite(ledN2, HIGH);
      }
      break;
    case 4:
      if (hora < 12) {
        digitalWrite(ledM3, HIGH);
      } else if (hora > 11) {
        digitalWrite(ledN3, HIGH);
      }
      break;
    case 5:
      if (hora < 12) {
        digitalWrite(ledM4, HIGH);
      } else if (hora > 11) {
        digitalWrite(ledN4, HIGH);
      }
      break;
    case 6:
      if (hora < 12) {
        digitalWrite(ledM5, HIGH);
      } else if (hora > 11) {
        digitalWrite(ledN5, HIGH);
      }
      break;
    case 7:
      if (hora < 12) {
        digitalWrite(ledM6, HIGH);
      } else if (hora > 11) {
        digitalWrite(ledN6, HIGH);
      }
      break;
  }
```


## Protótipo #1
Em anexo a seguir são apresentadas imagens reais da primeira versão desse projeto.

<img src="https://imgur.com/JFXHqRa.jpg">

<img src="https://imgur.com/kRgb1lg.jpg">

## Dificuldades

- Organização da disposição dos fios e componentes na protoboard;
- Utilização da biblioteca (ArduinoRTClibrary.h) para o uso do RTC;
- Recepção de dados por meio do terminal realiza a leitura em binário;
- Problemas com o arduíno mega;


## Implementações Futuras

- LED's RGB para novos tipos de aviso ou informações;
- Caixa maior e com mais compartimentos;
- Fonte de alimentação de energia interna por meio de bateria para tornar o projeto independente;
- Aplicação mobile para cadastro e gerenciamento das medicações e horários;
- Módulo bluetooth para sincronizar a aplicação com o arduíno;
- Display LCD apresentando informações referentes ao agendamento da medicação e horário atual;
- Aperfeiçoamento da cobertura de horário dos alertas;


