# Uma rápida conversa sobre visão computacional.
## Para que usar visão computacional?
Se você passou pelo tópico [visão computacional #1](https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%231#uma-r%C3%A1pida-conversa-sobre-vis%C3%A3o-computacional), você já sabe o que é visão, como nós (e os robôs) identificamos objetos, pessoas etc. Porém, você já se perguntou para que serve essa identificação no mundo da robótica?

#### Pequenos exemplos de visão:
**Antes** de partirmos para exemplos em robôs, vamos pensar no nosso dia a dia. Quando vamos pegar um ônibus, como sabemos exatamente qual devemos pegar? Geralmente identificamos o número ou o nome na frente (você pode usar outras técnicas de identificação de ônibus, sem problema), e isso é uma função da nossa visão.

Agora vamos pensar em um robô. Robôs de maneira geral utilizam sensores para enxergar o mundo, existem diversos tipos de sensores, mas vamos apenas nos concentrar em visão por enquanto. Nós seres humanos, enxergamos o mundo a partir dos nossos olhos, já os robôs são a partir das câmeras, destas existem diversos tipos, as mais comuns na robótica são:
* Câmeras RGB (cor);
* Câmeras de calor;
* Câmera Hiperespectral;
* Camera de profundidade.


<p align="center">
  <img width="800" height="460" src="https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/tipos-de-camera-fundo.jpg">
</p>

Perceba que uma destas câmeras se chamam RGB, você já se perguntou qual o motivo deste nome? RGB vem de _Red_, _Green_ e _Blue_ ou seja, estas câmeras enxergam o mundo utilizando estas três cores principais.  (**É importante saber disso!**)

#### Exemplos de visão na robótica
Com a habilidade de "ver" robôs ganham a aptidão de **identificar** e **aferir** objetos, lugares etc, conseguindo assim uma potencial autonomia. Fazendo uma pequena pesquisa podemos encontrar diversas aplicações de visão computacional em robôs de maneira geral.
*  [Braço robótico identificando cores e separando objetos a partir da sua cor.](https://www.youtube.com/watch?v=sob2mWHkQGg)
* [Robô treinando identificação de objetos](https://youtu.be/eT-2v6-xoSs)
* [Honda asimo e sua identificação do ambiente.](https://www.youtube.com/watch?v=QdQL11uWWcI)

Legal estes exemplos né? Sabia que **você consegue** fazer tudo isso? COMO? Vamos te apresentar a **ferramenta** para isso, logo abaixo:
 
## O que é o OpenCV?
[OpenCV](https://opencv.org/) (_Open Source Computer Vision Library_) é um conjunto de bibliotecas multiplataforma open source, totalmente livre ao uso acadêmico e comercial, para o desenvolvimento de aplicativos na área de Visão computacional. Dê uma pesquisada no [Site](https://opencv.org/) e deixe a sua curiosidade fluir, provavelmente você encontrará aplicações que não imaginava para visão computacional.

### Instalando o OpenCV
Caso você tenha adquirido o nosso kit, ele já vem **instalado**, porém, caso não o tenha, você pode seguir estes **tutoriais** para a instalação:
* [**Ubuntu**](https://pypi.org/project/opencv-python/)
* [**Windows**](https://www.learnopencv.com/install-opencv3-on-windows/)
* [**MAC**](https://www.learnopencv.com/install-opencv3-on-macos/)

Caso não consiga instalá-lo, pesquise em outras fontes! Ou fale com a gente.
 
## Exemplo prático
Você se lembra do primeiro vídeo, do braço robótico que identificava objetos pela cor? ~Não vamos fazer um braço robótico que faz a mesma coisa que o do vídeo~, porém, **vamos segmentar cores**. 

**Segmentação de cores** é a identificação e segregação daquela cor na imagem, por exemplo, abaixo temos uma imagem que mostra passo a passo como segmentamos e segregamos uma cor no ambiente. 

* Segmentação de cores
<p align="center">
  <img width="800" height="600" src="https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/red.png">
</p>


**Interessante, certo??**
Ficou curioso como foi feito isso? Vamos ao próximo [tutorial](https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%233) ! Até lá.
