# Parte 4: Tutoriais do ROS
Bom, como já dizia o antigo ditado “quem só olha menu passa fome”, vamos colocar a mão na massa com alguns passos e desafios.
## ÚLTIMA ETAPA: **_Colocando tudo para rodar_**
Agora que você está com tudo preparado e pronto para funcionar, vamos aprender a como fazer seus scripts rodarem!

* Primeiro passo, vamos abrir um novo terminal e usar o comando:

`roscore`

Isso ira Subir o ROS e deixá-lo pronto para funcionar!

* Segunda etapa será abrir um novo terminal e usar o comando abaixo para rodar o seu script do publisher:

`rosrun tutorial_de_robotica publisher.py`

Isso fará com que uma mensagem apareça repetidamente no seu terminal.

* Agora por último, vamos abrir um novo terminal e rodar o seu script do subscriber, para isso, use o comando abaixo:

`rosrun tutorial_de_robotica subscriber.py`

Isso fará com que uma outra mensagem apareça repetidamente neste novo tutorial, sempre que uma nova msg aparecer no último terminal!

**Resumo**
Nós teremos 3 janelas do terminal abertas, uma rodando o _roscore_ para garantir o funcionamento do ROS, uma para o seu publisher, e uma para o seu subscriber!

Deu tudo certo? Está empolgado para usar o ROS no seu robô? Basta continuar o seu aprendizado com a Learnbotics!