Olá senhoras e senhores!

Nesta página gostaria de apresenta-los todos os componentes individualmente e explicar resumidamente a sua função dentro do sistema do Learnbotics. Eles são em sua maioria impressos com impressoras FDM (Fused Deposition Modelling), que utilizam a geometria utilizada por um software de modelagem 3D para depositar o material fundido camada por camada. Essa técnica de manufatura permite criar geometria complexas com excelentes resultados e baixos custos e foi muito importante para nós durante a construção do robô.
Obs: As cores que as peças foram impressas dependiam da disponibilidade do filamento.

Então vamos às peças:

**1. Servomotor Dynamixel MX-28** 

Os servomotores são muito utilizados na área da robótica por possuírem uma característica muito importante: o controle do movimento. Através da programação conseguimos enviar comandos para o motor girar um número específico de vezes, ou numa angulação desejada, o que possibilita alcançar objetivos como deslocar objetos de uma posição para outra. com grande precisão.

No Learnbotics escolhemos o Dynamixel por ser um motor robusto, compacto e preciso, que, conectado ao Raspberry Pi, cumprirá as funções previamente programadas.

<p align="center">
  <img width="360" height="450" src="https://i.imgur.com/bFfqNeh.jpg">
</p>

**2. Chassi 1**

O Chassi 1 é o chassi principal do robô, responsável conectar diversos componentes através de seus furos. Esse componente também é fundamental para servir de base para a nossa bateria, componente de maior peso do robô, localizada estrategicamente no centro do robô para proporcionar equilíbrio e estabilidade.
 
<p align="center">
  <img width="600" height="450" src="https://i.imgur.com/nTAIprH.jpg">
</p>

**3. Chassi 2**

O Chassi 2 possui uma geometria muito simples, permitindo que se encaixe no Chassi 1 de maneira intuitiva seguindo a linha de raciocínio do Poka Yoke, tornando o seu encaixe a prova de erros. Esse chassi serve para servir de base para o Raspberry Pi e para a Webcam, além de proteger a bateria.


<p align="center">
  <img width="600" height="450" src="https://i.imgur.com/GOX65Oy.jpg">
</p>

**4. Chassi 3**

O Chassi 3 tem a função de segurar o mecanismo da Roda bamba em sua parte inferior e um conversor DC-DC na sua parte superior, unindo todos esses componentes no Chassi 1 através dos seus 6 parafusos.

<p align="center">
  <img width="450" height="500" src="https://imgur.com/174HoLQ.jpg">
</p>

**5. Capa**

A Capa do robô tem a função de proteger o Raspberry Pi e a Webcam, mantendo o design em formato de flecha para a frente.

<p align="center">
  <img width="600" height="500" src="https://imgur.com/M8QeFUA.jpg">
</p>


**6. Suporte para Servomotores**

Esse componente tem a função de fixar os servomotores ao Chassi principal, utilizando pinos para guiar a montagem.

<p align="center">
  <img width="500" height="600" src="https://imgur.com/icp73PL.jpg">
</p>

**7. Rodas traseiras**

As Rodas traseiras são conectadas aos servomotores através dos flanges do Dynamixel, que contém 9 furos para parafusos. Cada roda é controlada por um servomotor, dessa forma o acionamento assimétrico dos motores permite com que o robô gire para os lados.

<p align="center">
  <img width="500" height="600" src="https://imgur.com/ZIo64vk.jpg">
</p>

**8. Flanges Dynamixel**

Os flanges são peças que vem em conjunto com o Dynamixel e que tem a função de conectar este motores a outros componentes e transmitir o seu movimento. 

<p align="center">
  <img width="300" height="380" src="https://imgur.com/i4Buvj8.jpg">
</p>

9. Esfera de 15mm

A esfera faz parte do conjunto da Roda boba, e serve para servir como roda frontal do robô, girando em qualquer direção livremente sendo guiada pelas rodas traseiras.

10. "EmpurraEsfera"

Essa peça tem a função de manter a esfera sempre tocando ao chão. Sua geometria foi construída para gerar o mínimo de atrito na esfera para que o movimento seja suave e contínuo.

11. "SeguraEsfera"

Este é o terceiro elemento do conjunto da Roda boba, que por sua vez vai ser a peça que estará conectada ao Chassi3 e abrigará os 2 componentes anteriores dentro de sua carcaça.

12. Raspberry Pi

Este é o cérebro do robô. Responsável por fazer a comunicação entre os componentes eletrônicos, o Raspberry é um computador em uma única placa, onde programas podem ser instalados e periféricos porem ser conectados a suas portas USB. Esse dispositivo foi criado com a intenção de promover o ensino da ciência da computação, e por isso se alinhou perfeitamente com nossos objetivos nesse projeto.