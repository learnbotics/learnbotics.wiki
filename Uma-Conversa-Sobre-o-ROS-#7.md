# Parte 4: Tutoriais do ROS
Bom, como já dizia o antigo ditado “quem só olha menu passa fome”, vamos colocar a mão na massa com alguns passos e desafios.
## 4ª Etapa: **_Criando seu primeiro Script_**
Agora que você já tem o seu workspace e o seu primeiro pacote, vamos criar dois scripts simples para que você consiga visualizar como o ROS funciona na prática. Esses scripts serão um Publisher que irá constantemente enviar a mensagem “Oi, estou publicando”, e um Subscriber que estará constantemente ouvindo esta mensagem.

Vamos lá, seu primeiro passo será criar uma pasta chamada scripts dentro do seu pacote que você chamou de tutorial_de_robotica. Para isso, nós vamos abrir uma nova janela de terminal, com ctrl+alt+t, e vamos nos deslocar até o seu pacote com o comando:

`cd learnbotics_ws/src/tutorial_de_robotica`

*  Uma vez dentro do seu pacote, vamos então criar uma nova pasta para que você abrigue seus scripts. Para isso, vamos usar o comando:

`mkdir scripts`

O próximo passo é criar um novo script que irá conter o seu programa do publisher. Um script nada mais é que um programa escrito em uma linguagem de programação (no nosso caso Python) que funciona como uma receita de bolo para o computador seguir.

Então vamos lá: vamos abrir nosso editor de programas e escrever um novo script, igual ao mostrado abaixo:

```
#!/usr/bin/env python

import rospy
from std_msgs.msg import String

def publisher():
    rospy.init_node('talker', anonymous=True)

    pub = rospy.Publisher('chatter', String, queue_size=10)
    
    rate = rospy.Rate(10) # 10hz

    while not rospy.is_shutdown():
        i = 0
        hello_str = "Oi, estou publicando_" + str(i)
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()
        i = i+1

if __name__ == '__main__':
    try:
        publisher()
    except rospy.ROSInterruptException:
        pass
```

O próximo passo, bastante importante, é salvar o nosso programa como um script.

* Para isso vamos usar o ctrl+s, navegar até a pasta scripts que criamos agora a pouco, e vamos salvar o programa com o nome de publisher.py

Um detalhe importante: quando um programa é escrito em python, na hora de salvá-lo, temos que especificar que é um script em python, e para isso usamos a extensão de arquivo .py, então sempre que você ver algum arquivo que tem .py escrito no seu nome, você já sabe que é um script em python!

Após salvar o programa, o próximo passo é de torná-lo executável. **O que é isso?** Bom, apenas salvar um programa não o torna “reconhecível” para o computador. Para que o computador possa enxergá-lo como um programa, devemos transformá-lo em um arquivo executável.

* Para isso, vamos primeiro navegar até a pasta onde o programa está, para isso vamos usar o comando:

`cd learnbotics_ws/src/tutorial_de_robotica/scripts`

* Depois disso, vamos utilizar o comando:

`chmod +x publisher.py`

Após usar este comando, o seu programa pode ser reconhecido pelo seu computador!

Agora que você já tem um programa que usa o ROS para falar, que tal fazer um programa que usa o ROS para ouvir? Siga para a [próxima página](https://github.com/leo5on/Learnbotics/wiki/Uma-Conversa-Sobre-o-ROS-%238) que temos um desafio te aguardando!
