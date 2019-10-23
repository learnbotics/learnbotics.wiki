# **Parte 1: INTRODUÇÃO**
## O que é o ROS?
A palavra ROS é, na verdade, uma sigla em inglês, que significa Robot Operating System, e isso pode ser traduzido para o português como “Sistema Operacional dos Robôs”.

Para facilitar, vamos pensar um pouco no Windows. O Windows, o sistema operacional de computadores mais conhecido, é responsável por fazer a comunicação entre você, usuário do computador, e os componentes do seu computador que devem realizar tarefas. Por exemplo, se você deseja salvar um arquivo no seu HD, você deve dizer isso ao seu computador, porém, você não pode simplesmente falar “computador, salva esse arquivo no meu HD.”, não é mesmo? Ele não iria entender. Então como você faz isso?

No seu computador com Windows, por exemplo, você tem a possibilidade de usar o seu mouse para arrastar um arquivo para dentro do local onde você deseja salvá-lo. Agora você pode estar pensando, “Tá, ok. Mas eu já sabia disso”. Porém o que é importante entender aqui, é que o computador só entende que você arrastar algo para salvar é um comando, porque o seu sistema operacional traduz esse gesto de arrastar o arquivo, em um comando em uma linguagem que o computador seja capaz de entender.

Agora, o que isso tem a ver com o ROS? Bom, se você tem um robô, que como você já sabe, é composto por diversos setores, por exemplo, diversos motores para movimentação, como você controla esse robô? Aí é que entra o ROS. O ROS é uma espécie de interface amigável para você se comunicar com as partes do seu robô. Pense no ROS como um tradutor em tempo real de “robozês”, você fornece o comando, o ROS interpreta seu comando, e traduz ele para uma linguagem que seu robô entenda.

## Como funciona o ROS?
Primeiramente, vamos revisar os componentes de um robô humanoide. Com o intuito de imitar um corpo humano, o que um robô humanoide possui? Começando de cima para baixo, temos uma cabeça, um pescoço, um tronco, braços, pernas e pés. O que há em cada uma dessas partes? Bom, novamente começando pela cabeça, temos sensores ópticos, como por exemplo câmeras. Passando para o pescoço, temos motores que simulam os movimentos de uma articulação, e a mesma ideia vale para as articulações do tronco, dos braços e das pernas.

Sabemos que cada um desses dispositivos tem as próprias funções. Então agora vamos pensar um pouco. Digamos que o seu robô tem a seguinte missão: encontrar uma bola vermelha e andar até ela. Como o seu robô deveria proceder?
A forma mais rápida de fazer isso é fazendo com que ele enxergue através da câmera, e quando ele identificar a bola vermelha, ele envie de forma automática os comandos aos motores responsáveis para que façam com que ele ande.

Mas, para fazer essa comunicação interna, o seu robô precisaria de um cérebro, certo? Aí é que entra o ROS. Nesse cenário, o ROS funcionará como um grande cérebro responsável por receber os impulsos enviados por todos os dispositivos (câmeras ou motores), e transmiti-los entre eles. O diagrama abaixo ilustra como seria esse funcionamento.

![Ros_cerebro](https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/Ros_cerebro.png)

Então, no cenário que estamos analisando, como seria o funcionamento do robô durante a missão? Primeiro passo seria você dar o comando ao ROS para que o robô inicie a missão. Depois disso, o ROS se tornará o responsável por fazer a comunicação interna do robô. Primeiro passo então, seria de mandar um comando para que a câmera procure pela bola vermelha, certo? Depois da câmera ter encontrado a bola vermelha em sua imagem, ela irá mandar um sinal de ok para o ROS, que em sequência enviará um sinal de ok para que os motores façam o robô andar em direção a bola vermelha.

Talvez você esteja se perguntando agora, “e se eu mudar a bola de lugar?”, bom, não se preocupe, porque o ROS estabelece essa comunicação em tempo real, por tempo indeterminado. Ou seja, essa comunicação entre os sensores está sendo feita instantaneamente pelo tempo que for necessário.

Agora que você entendeu o que é o ROS, vamos ver um pouco de [Conceitos Básicos!](https://github.com/leo5on/Learnbotics/wiki/Uma-Conversa-Sobre-o-ROS-%232)!


