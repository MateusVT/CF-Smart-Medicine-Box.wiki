# Smart Medicine Box

<p align="justify">
O projeto "Smart Medicine Box" relatado neste documento foi desenvolvido como forma de avaliação para a disciplina de Computação Física ministrada pelo professor Radames Juliano Halmeman e continuará a ser aperfeiçoado após a conclusão da mesma pois será reaproveitado como parte do projeto de iniciação ciência orientado pelo professor Marco Aurélio Graciotto Silva, intitulado "Introdução à Computação com Internet das Coisas". O termo Internet das Coisas (IoT) basicamente  refere-se a uma rede de objetos físicos, veículos, prédios entre outras  que possuem tecnologia embarcada, sensores e conexão com rede capaz de coletar e transmitir dados. O objetivo desse projeto é justamente desenvolver um dispositivo com capacidade básica de processamento e de se comunicar, ou seja enviar e receber informações a outros dispositivos, além de possuir algum tipo de sensor de fenômenos físicos, como velocidade, luz, calor, eletromagnetismo, radiação, etc, um dispositivo com essas características é conhecido como "Objeto Inteligente" no contexto de IoT.
Espera-se que as instruções descritas neste documento possibilitem que outras pessoas também sejam capazes de desenvolver esse projeto com facilidade criando assim sua própria <b>Smart Medicine Box</b>.   
</p>

## Ambiente de Desenvolvimento
* Linguagem de Programação C (Arduino)
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* [Autodesk Circuits](circuits.io/)



## Componentes Físicos

1x Arduíno Mega 2560 + Cabo USB;

<img src="http://lghttp.57222.nexcesscdn.net/803B362/magento/media/catalog/product/cache/1/image/650x/040ec09b1e35df139433887a97daa66f/a/r/arduino_mega_2560_-_compat_vel_cabo.jpg"  width="300" height="300">

O Arduino Mega 2560 é uma placa de microcontrolador baseada no ATmega2560. Ele possui 54 pinos de entradas/saídas digitais, 16 entradas analógicas,4 UARTs (portas seriais de hardware), um oscilador de cristal de 16 MHz, uma conexão USB, uma entrada de alimentação, uma conexão ICSP e um botão de reset. O código fonte do nosso projeto é carregado neste microcontrolador que age como "cérebro" do nosso projeto, gerenciando os sensores e atuadores conectados a ele de forma a gerenciar as entradas e saídas da interação com o usuário.


1x Protoboard 830 furos;

<img src="https://http2.mlstatic.com/protoboard-830-furos-D_NQ_NP_19150-MLB20166551113_092014-O.jpg"  width="300" height="300">

1x Caixa de Remédios;

<img src="http://www.lojadoavo.com.br/Assets/Produtos/SuperZoom/porta%20comprimido%20dia%20%20e%20noite%20sanremo_635966732998487556.jpg"  width="300" height="300">

2x Botões Táteis;

<img src="https://http2.mlstatic.com/D_Q_NP_650233-MLB26273588364_112017-Q.jpg"  width="300" height="300">

1x Buzzer (5V);

<img src="http://lghttp.57222.nexcesscdn.net/803B362/magento/media/catalog/product/cache/1/image/650x/040ec09b1e35df139433887a97daa66f/b/u/buzzer_5v.jpg"  width="300" height="300">

1x RTC 1302; 

<img src="http://img.dxcdn.com/productimages/sku_417961_1.jpg"  width="300" height="300">

14x Led Verde;

<img src="https://www.roboshop.com.tr/image/cache/catalog/Urunler/Komponent/LED/5mm/yesil-led-800x800.jpg"  width="300" height="300">

14x Resistores (300Ω);

<img src="http://ses-store.com/admin/productimages/Resistor%20300%20Ohm%20%200.25W/300OHM.jpg"  width="300" height="300">

2x Resistores (10KΩ);

<img src="https://cdn.shopify.com/s/files/1/1490/5112/products/02711126_00_eca1f399-7195-4948-bae9-e7212907833d_grande.jpg?v=1478045084"  width="300" height="300">

Jumpers;

<img src="http://www.persystence.com.br/wp-content/uploads/2015/12/VUPN7079.jpg"  width="300" height="300">

 
## Arquitetura do Circuito
<img src="https://i.imgur.com/0JlV188.png"  width="900" height="350">

## Código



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
}
```


## Implementações Futuras
