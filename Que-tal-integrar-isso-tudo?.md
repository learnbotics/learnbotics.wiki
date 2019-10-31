# Visão computacional + cinemática
Se você chegou até aqui, meus **parabéns**! Saiba que você está no caminho certo, e que se você conseguiu entender tudo que foi passado aqui, com certeza o céu é o limite.  

Como foi visto anteriormente, você aprendeu sobre [visão computacional](https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%231) e os [marco fiduciais](https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%234#o-que-s%C3%A3o-marcos-fiduciais), certo? Além de ter tido contado com o [Dynamixel](https://github.com/leo5on/Learnbotics/wiki/Dynamixels-%233), um servo motor poderoso que tem um ótimo suporte para o ROS.**Que tal integrar esses dois mundos?** Não se preocupe, vai ser bem fácil, estaremos juntos nessa!

## Integrando arucos + dynamixel
Agora não há necessidade de aprender conceito, certo? Vamos por a mão na massa! O que vamos fazer agora é o seguinte: **Nosso robô irá identificar um Aruco de determinado ID e irá se mover para trás, simples assim.** Para fazer esse desafio você precisa ter passado pelas seguintes páginas:
* [ROS](https://github.com/leo5on/Learnbotics/wiki/Uma-Conversa-Sobre-o-ROS)
* [Visão computacional](https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%231#uma-r%C3%A1pida-conversa-sobre-vis%C3%A3o-computacional);
* [Conhecendo o Dynamixel](https://github.com/leo5on/Learnbotics/wiki/Dynamixels-%231);
* [Apresentando o seu robô](https://github.com/leo5on/Learnbotics/wiki/Apresenta%C3%A7%C3%A3o-dos-componentes);
* [Montando seu robô](https://github.com/leo5on/Learnbotics/wiki/Manual-de-Montagem-Learnbotics).
* Ligando a Raspberry

**Caso não tenha visto estes conceitos, volte lá e dê uma olhada antes de prosseguirmos**.

## Vamos por a mão na massa
Antes de começarmos a apresentar o código, precisamos iniciar os dynamixels, você já deve ter visto como configurar o seus dynamixels, então, neste tutorial, não iremos apresentar como inicia-los. Mas caso você não lembre:
```roslaunch dynamixel_tutorials controller_manager.launch ``` 

E logo depois:

```roslaunch dynamixel_tutorials controller_spawner.launch```

**Estes launchers vão iniciar seus motores** como mostrado nos tutoriais dos dynamixels.

### Vamos ao código

```
#!/usr/bin/env python

import rospy
import sys
import cv2
import numpy as np
from std_msgs.msg import Float64
from std_msgs.msg import String
from sensor_msgs.msg import Image
from dynamixel_msgs.msg import JointState

# A classe Motor_movement tem como intuito o controle dos dynamixels
class motor_movement():

    def __init__(self):

        # Subscribers nos tópicos dos motores (joint1 e joint2)
        self.joint1_sub = rospy.Subscriber("/joint1_controller/state", JointState, self.joint1_callback)
        self.joint2_sub = rospy.Subscriber("/joint2_controller/state", JointState, self.joint2_callback)

        # Publicar nos tópicos dos motores para que eles se movimentem
        self.joint1_pub = rospy.Publisher("/joint1_controller/command", Float64, queue_size=10)          # joint1
        self.joint2_pub = rospy.Publisher("/joint2_controller/command", Float64, queue_size=10)         #  joint2

        # Váriaves
        self.joint1_position = 0
        self.joint2_position = 0

    # Função de callback para saber a posição do dynamixel joint 1.
    def joint1_callback(self, msg):
        self.joint1_position = msg.current_pos
    
    # Função de callback para saber a posição do dynamixel joint 2.
    def joint2_callback(self, msg):
        self.joint2_position = msg.current_pos
        
    # Função para publicar a posição desejada.       
    def pub_movement(self, joint1, joint2):
        self.joint1_pub.publish(joint1)
        self.joint2_pub.publish(joint2)


# A classe Image é para a identificação do Aruco.
class image():
   
    def __init__(self):
        # Vamos trabalhar com arucos da família original.
        self.dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_ARUCO_ORIGINAL)
        # Pegando a imagem da câmera
        self.cap = cv2.VideoCapture(0)

    def capture(self):
        # Estanciando a classe anterior a váriavel m_v
        self.m_v = motor_movement()
        
        # Váriavel da imagem
        __, frame = self.cap.read()
        print(frame)
        # Convertando em escala de cinza
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        # Aplicando o dicionário
        res = cv2.aruco.detectMarkers(gray, self.dictionary)
        # Lógica de identificação dos arucos
        if len(res[0]) > 0:
            cv2.aruco.drawDetectedMarkers(frame,res[0],res[1])
            #Lógica para mandar a informação de posição para o motor
            if res[1][0] == 8:
                self.m_v.pub_movement(0, 4000)
            else: 
                self.m_v.pub_movement(4000, 0)
        

        #cv2.namedWindow('cv_image', cv2.WINDOW_NORMAL)
        cv2.imshow('frame',frame)
        if cv2.waitKey(1) & 0xFF == ord('q'):
            quit()


def main():
    im = image()
    # Começando o nó para os motores funcionarem
    rospy.init_node("joints", anonymous=True)
    # Frequência
    rate = rospy.Rate(60)
    
    while(not rospy.is_shutdown()):
        im.capture()
        rate.sleep()

if __name__ == "__main__":
    main()
```

O código acima une o conceito de visão computacional com arucos e os dynamixels. Como você pode ter percebido, há duas classes neste código, devidamente comentadas, mas vamos explica-las. A classe **motor_moviment()** trabalha apenas com os dynamixels, ou seja, ela é uma classe exclusiva para se comunicar com estes motores. Já a classe **capture()** serve para identificar os arucos e se comunicar com a classe **motor_moviment()**. Preferimos fazer desta forma a fim de não ter dois algoritimos para essa aplicação.

#### Entendendo o código
Há duas partes que são interessantes serem comentadas aqui:

```
        # Lógica de identificação dos arucos
        if len(res[0]) > 0:
            cv2.aruco.drawDetectedMarkers(frame,res[0],res[1])
            #Lógica para mandar a informação de posição para o motor
            if res[1][0] == 8:
                self.m_v.pub_movement(0, 4000)
            else: 
                self.m_v.pub_movement(4000, 0)
```
O trecho acima apresenta a lógica para mandar a posição para os motores, isso é feito a partir da identificação do **ID** do aruco. ``` if res[1][0] == 8:``` É a lógica feita para que se mova.
Já a mensagem enviada é ``` self.m_v.pub_movement(0, 4000)```, ou seja, se identificar o aruco de ID 8, mova para esta posição, caso identifique outro ID, vá para outra posição.

## Desafio Final_1:
Agora que apresentamos este algoritimo que identifica arucos e faz o seu robô se movimentar, que tal você cumprir um pequeno desafio? O **GRANDE DESAFIO FINAL**!!

O desafio será o seguinte:
* Caso o robô identifique o aruco de ID 1 da família original, faça ele dar meia volta para esquerda;
* Caso o robô identifique o aruco de ID 3 da família original, faça ele dar meia volta para direita;
* Ao final, tente fazer uma arena com vários arucos dispostos, e faça o seu robô se mexer ao ler os arucos.

## Desafio Final_2
Você foi apresentado a segmentação de cores, que tal construír um algoritimo que faça seu robô seguir uma cor especifica?
**Dicas**: 
* Revise o programa de segmentação de cores;
* A comunicação com os dynamixels está presente neste tutorial;
* **PESQUISE**!

# Conclusão

Esperamos que você tenha gostado dessa aventura que foi o inicio da robótica, saiba que tem muito ainda pela frente, não desista e nem se acustume com o que sabe. Um grande abraço, equipe **LEARNBOTICS**.