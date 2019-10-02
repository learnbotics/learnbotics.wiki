# Mãos a obra!
## Primeira parte: _O código_

```#!/usr/bin/env python

import rospy
import sys
import cv2
import numpy as np
from std_msgs.msg import Float64
from std_msgs.msg import String
from dynamixel_msgs.msg import JointState
from math import pi

# Classe responsável por todas as variáveis, funções e métodos usados no movimento dos motores
class motor_movement():

    def __init__(self):

        # subscribers dos tópicos de feedback dos dynamixels
        self.dyna1_sub = rospy.Subscriber("/joint3_controller/state", JointState, self.dyna1_callback)
        self.dyna2_sub = rospy.Subscriber("/joint4_controller/state", JointState, self.dyna2_callback)

        # publishers que publicam nos tópicos de comando dos dynamixels
        self.pub_dyna1 = rospy.Publisher("/joint3_controller/command", Float64, queue_size=10)          # motor 1
        self.pub_dyna2 = rospy.Publisher("/joint4_controller/command", Float64, queue_size=10)         # motor 2

        # variáveis iniciais
        self.dyna1_position = 0
        self.dyna2_position = 0

    # callback do primeiro motor
    def dyna1_callback(self, msg):
        self.dyna1_position = msg.current_pos
    
    #callback do segundo motor
    def dyna2_callback(self, msg):
        self.dyna2_position = msg.current_pos

    # método para saber a posição atual do motor 1
    def get_dyna1_position(self):
        return self.dyna1_position

    # método para saber a posição atual do motor 2
    def get_dyna2_position(self):
        return self.dyna2_position
        
    # método responsável por especificar o que será publicado em cada tópico
    def pub_movement(self, dyna1, dyna2):
        self.pub_dyna1.publish(dyna1)
        self.pub_dyna2.publish(dyna2)

def main():

    # Inicia o nó do ROS de uma forma anônima pra evitar repetição do nome
    rospy.init_node("pan_tilt", anonymous=True)

    # Essa linha é responsável por iniciar a classe que controla os comandos de movimento do motor
    mm = motor_movement()

    # Aqui temos o ato de passar os valores das variáveis da classe, para variáveis que podemos manipular
    dyna1_pose = mm.get_dyna1_position()
    dyna2_pose = mm.get_dyna2_position()

    # Aqui vamos estipular que o novo comando dos motores será sempre a posição atual mais uma volta completa
    dyna1_goal = dyna1_pose + (2*pi)
    dyna2_goal = dyna2_pose + (2*pi)

    # Essa linha da propriamente dito o comando para o robô andar
    mm.pub_movement(dyna1_goal,dyna2_goal)

    # Essa linha faz com que o programa se repita até que ctrl+c seja usado no terminal que roda o programa
    rospy.spin()

if __name__ == "__main__":
    main()
```

Esse script tem a função de fazer os dois motores das suas rodas girarem uma volta completa, fazendo assim o seu robô andar um pouco pra frente.

## Segunda parte: _Executando o código_
Vamos colocar para funcionar? Faça uma cópia do programa e salve como cinematica_1.py no seu pacote dos dynamixels que se encontra no repositório que você clonou.
**Lembre-se de ir até a pasta onde está o script e dar o comando para torna-lo executável:**
```
chmod +x cinematica_1.py
``` 
Para rodar, alguns comandos:

``` roscore ```

``` rosrun progs_modelo cinematica_1.py```

**Funcionou?** Caso aconteça algum imprevisto, lembre-se, pesquise!

## Terceira parte: _Analisando o código_ 
O código está todo comentado, isso foi pensado para ver se você precisaria de uma explicação mais detalhada para entendê-lo. Caso precise, só dar uma olhada abaixo e ver a explicação passo a passo.

Primeiramente, precisamos dizer ao ambiente de execução do sistema operacional, que estaremos trabalhando em Python. Para isso usamos a linha a seguir:
``` 
#!/usr/bin/env python
```

Depois nós vamos dizer ao programa todas as bibliotecas e módulos de bibliotecas que vamos utilizar:
```
import rospy
import sys
import cv2
import numpy as np
from std_msgs.msg import Float64
from std_msgs.msg import String
from dynamixel_msgs.msg import JointStater
from math import pi
```

Depois desses detalhes, o sistema operacional e o programa sabem o que eles terão que usar para trabalhar. Então podemos começar o programa propriamente dito. O primeiro passo é declarar a Classe que será responsável por designar trabalhos e funções aos métodos que estão dentro dela. Para isso fazemos o seguinte:
```
class motor_movement():

    def __init__(self):

        # subscribers dos tópicos de feedback dos dynamixels
        self.dyna1_sub = rospy.Subscriber("/joint3_controller/state", JointState, self.dyna1_callback)
        self.dyna2_sub = rospy.Subscriber("/joint4_controller/state", JointState, self.dyna2_callback)

        # publishers que publicam nos tópicos de comando dos dynamixels
        self.pub_dyna1 = rospy.Publisher("/joint3_controller/command", Float64, queue_size=10)          # motor 1
        self.pub_dyna2 = rospy.Publisher("/joint4_controller/command", Float64, queue_size=10)         # motor 2

        # variáveis iniciais
        self.dyna1_position = 0
        self.dyna2_position = 0
```
Nessa parte do programa nós iniciamos a Classe motor_movement() e dizemos todas as informações iniciais sobre ela. Essas informações iniciais são os subscribers do ROS que vamos utilizar, os publishers do ROS que vamos utilizar e alguns valores iniciais para variáveis que serão usadas mais na frente dentro da classe.

Feito isso, nós podemos começar a escrever os métodos que estarão dentro da Classe motor_movement(). O primeiro deles é:
```
# callback do primeiro motor
    def dyna1_callback(self, msg):
        self.dyna1_position = msg.current_pos
```
O que esse método faz é funcionar como um callback para o subscriber self.dyna1_sub, ou seja, toda vez que alguma nova informação for atualizada nesse tópico, esse método iŕa pegar a informação da posição atual do motor e iŕa atribuí-la a variável self.dyna1_position.

O próximo método tem uma função semelhante, porém para o subscriver self.dyna2_sub:
```
#callback do segundo motor
    def dyna2_callback(self, msg):
        self.dyna2_position = msg.current_pos
```

Bom, com esses métodos os valores das posições dos motores estão sendo atribuí-dos às variáveis self.dyna1_position e self.dyna2_position. Porém, para que a gente possa acessar essas informações dentro das variáveis, nós precisamos de um método para buscá-las, como o método abaixo:
```
# método para saber a posição atual do motor 1
    def get_dyna1_position(self):
        return self.dyna1_position
```
O método get_dyna1_position() faz a única função de retornar o valor que está dentro da variável self.dyna1_position para que nós possamos usá-la.

O método abaixo faz a mesma coisa para a variável self.dyna2_position:
```
# método para saber a posição atual do motor 2
    def get_dyna2_position(self):
        return self.dyna2_position
```

O próximo método é responsável por efetuar as publicações nos tópicos que darão os comandos para os motores mexerem:
```
# método responsável por especificar o que será publicado em cada tópico
    def pub_movement(self, dyna1, dyna2):
        self.pub_dyna1.publish(dyna1)
        self.pub_dyna2.publish(dyna2)
```
Esse método recebe dois valores, _dyna1_ e _dyna2_ que serão os valores de angulo a serem publicados nos tópicos de comandos dos motores.

Todos esses métodos são as funções que você pode pedir para que seu programa execute. A parte a seguir é de fato a parte que comanda a execução dessas funções e a sua ordem:
```
def main():

    # Inicia o nó do ROS de uma forma anônima pra evitar repetição do nome
    rospy.init_node("pan_tilt", anonymous=True)

    # Essa linha é responsável por iniciar a classe que controla os comandos de movimento do motor
    mm = motor_movement()

    # Aqui temos o ato de passar os valores das variáveis da classe, para variáveis que podemos manipular
    dyna1_pose = mm.get_dyna1_position()
    dyna2_pose = mm.get_dyna2_position()

    # Aqui vamos estipular que o novo comando dos motores será sempre a posição atual mais uma volta completa
    dyna1_goal = dyna1_pose + (2*pi)
    dyna2_goal = dyna2_pose + (2*pi)

    # Essa linha da propriamente dito o comando para o robô andar
    mm.pub_movement(dyna1_goal,dyna2_goal)

    # Essa linha faz com que o programa se repita até que ctrl+c seja usado no terminal que roda o programa
    rospy.spin()
```

E na parte abaixo, nós simplesmente damos um "sinal verde" para que o programa comece:
```
if __name__ == "__main__":
    main()
```

E com isso temos o nosso programa para mexer os Dynamixels.

## Que tal um **Desafio** ?

Agora que você sabe como fazer o seu robô andar pra frente fazendo as rodas darem uma volta completa a cada comando, porque você não tenta fazer o seu robô andar para trás? E depois, mais avançado, porque não tenta fazer com que ele dê a volta? 

* Lembrando sempre: Na dúvida? **Pesquise!**