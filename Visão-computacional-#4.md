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

Vamos agora identificar um Aruco!! Abaixo segue o código. **Não** se preocupe se não entender inicialmente, iremos explica-lo.

```

import sys
import numpy as np
import cv2
# Capturando o video
cap = cv2.VideoCapture(0)

# Dicionário dos arucos------------------------------------------

#dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_5X5_1000)
dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_6X6_250)
#dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_ARUCO_ORIGINAL)

# ---------------------------------------------------------------

while(True):
    # Pegando frame por frame
    ret, frame = cap.read()
    # Aplicando filtro de cinza
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    # Utilizando a função de identificar arucos
    res = cv2.aruco.detectMarkers(gray, dictionary)
    
    # Lógica para desenhar o ID e o corner principal
    if len(res[0]) > 0:
        cv2.aruco.drawDetectedMarkers(frame,res[0],res[1])

    cv2.namedWindow('frame', cv2.WINDOW_NORMAL)
    cv2.imshow('frame',frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()

#%%

```
#### Explicando:


```
#dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_5X5_1000)
dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_6X6_250)
#dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_ARUCO_ORIGINAL)
``` 
Na linha 10 a 12 temos os dicionários de arucos, estes dicionários remetem aos arucos e suas famílias. Por exemplo, o cv2.aruco.dict_6x6 tem todos os arucos da família 6x6.

``` 
    res = cv2.aruco.detectMarkers(gray, dictionary)
```
Na linha 22 apresenta uma função cv2.aruco que utiliza um objeto detectMarkers, ele identifica os arucos a partir do dicionário.

```
    if len(res[0]) > 0:
        cv2.aruco.drawDetectedMarkers(frame,res[0],res[1])
```
Na linha 25 a 26 temos um condicional que se ele identificar um aruco ele deve desenhar o corner principal e o ID do aruco.

### Rodando o código
Vamos colocar para **funcionar**? Faça uma cópia do programa e salve como aruco_vision.py no seu workspace. Se lembre de dar o comando para torna-lo executável:
```
chmod +x aruco_vision.py
```
Para rodar, apenas escreva: ```python aruco_vision.py```

**Eai, funcionou? Caso tenha um emprevisto, lembre-se **pesquise**!

### Agora você exercitando:
Agora que você já sabe identificar **Arucos**, crie uma lógica que tire uma foto após identificar o Aruco! Como dica, tente procurar outros exemplos na internet, se lembre dos links que disponibilizamos aqui!

## Conclusão
Você teve uma breve apresentação sobre o OpenCV  e marcos fiduciais, agora você sabe muito mais sobre visão computacional do que a maioria das pessoas. Saiba que isso é muita coisa, fique feliz!!
