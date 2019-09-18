# O que são marcos fiduciais?
Talvez você já ouviu falar sobre **QRcodes** ou **Apriltags**, mas dificilmente de **ARUCOS**. Vamos explicar a partir dos conhecidos e depois chegamos no Aruco, certo?
## Explicando
**QRcodes** é um código de barras (igual a de boletos) que pode ser escaneado usando uma câmera. Talvez seu telefone celular consiga escanear um. Eles são usualmente utilizados em estabelecimentos de serviço para encaminhar o usuário à um site especifico. A pouco tempo o Instagram utilizou este tipo de código para que os usuários consigam compartilhar suas "páginas" apenas por meio deste código. 

**Resumindo**: QRcodes, Apriltags e Arucos são códigos que trazem informações, comumente chamados de marcos fiduciais. **Mas o que isso tem a ver com robótica?** Calma jovem padawan, tudo ao final fará sentido.
* Marcos fiduciais

FIGURA


## Aplicações na robótica.
Como haviamos comentado antes, um QRcode, Apriltags ou Aruco contém informações, a questão é, que tipo de informações eles dão e o que nós utilizamos no mundo da robótica. Vamos nos concentrar em **Arucos**, já que vamos utiliza-los nos nossos exemplos e desafios, mas não deixe de estudar os finitos tipos de marco fiduciais!

Na robótica há um conceito chamado **POSE**, que não é nada mais que a **posição** de um robô em relação a algo. Essa posição é comumente utilizada nos planos X,Y e Z, como podemos ver na imagem do nosso robô, logo abaixo. Saber a pose na robótica tem uma grande relevância quando queremos que o nosso robô tenha uma autonomia.

* Frames da pose

FIGURA DO ROBOZIN


Conseguiu entender a importância de sabermos a **exata posição**? Vamos pensar em algo mais prático: Imagine, você, tendo que explorar uma caverna que ninguém nunca explorou. Você tem como função explora-la e construír um mapa dela. À medida que você entra na caverna, mais dificil fica de se localizar, já que toda a sua referência de localização (a entrada) já ficou para trás. Para solucionar isso, podemos utilizar um GPS, IMU, odometria (quando tratamos de robôs). 

Certo, mas qual o motivo de estarmos falando de **_pose_**? Pelo fato que se quisermos nos referênciar a partir de um ARUCO, nós podemos!!! Ou seja, quando tivermos uma aplicação que o nosso robô tenha que **identificar** um ARUCO para **saber** a sua **posição**, nós podemos fácilmente!

### Mas como isso é possível?
Você se lembra do nosso papo sobre **_features_**? Bom, cada Aruco (sim, são muitos) tem as suas características, e são caracterizados em familias, essa segregação é a partir do tamano do aruco. Cada Aruco tem um **ID próprio**, como se fosse um nome, ou seja, um aruco da família 5x5 com ID 1 é diferente do Aruco da mesma família com um ID diferente.

**Todo Aruco** há um corner principal, e esse corner, sempre estará na mesma posição, mesmo se o Aruco for rotacionado, como pode ser mostrado abaixo:

*Corner
IMAGEM DO CORNER rotacionado

Isso é de suma importância para se encontrar a pose, já que iremos saber se o robô está rotacionado ou deslocado em relação a este corner. Abaixo temos uma figura mostrando a pose dos Arucos.

*Pose dos arucos

Imagem da pose


[**Caso você queira aprender mais sobre arucos, dê uma olhada neste link**](https://docs.opencv.org/trunk/d5/dae/tutorial_aruco_detection.html)

# Exercitando

Vamos agora identificar um Aruco!!