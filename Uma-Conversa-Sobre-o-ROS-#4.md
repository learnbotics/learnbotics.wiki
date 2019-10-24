# Parte 4: Tutoriais do _ROS_
Bom, como já dizia o antigo ditado “quem só olha menu passa fome”, vamos colocar a mão na massa com alguns passos e desafios. 

## 1ª Etapa: **_Criando seu Workspace_**
Agora que você já sabe ligar sua Raspberry Pi, e fazer algumas coisas básicas com ela, vamos dar início a sua jornada com o ROS.

O primeiro passo, é criar o seu Workspace. Para fazer isso, temos algumas etapas que precisamos fazer:
* Primeiro de tudo, vamos abrir o nosso terminal da Raspberry:

`Ctrl+Alt+T`

* O próximo passo é criar uma nova pasta, que será o seu Workspace. Vamos chamar seu primeiro workspace de learnbotics_ws. Para isso você deve digitar o seguinte no terminal:

`mkdir -p ~/learnbotics_ws/src`

* Agora que você já tem a sua pasta, precisamos compilá-la para que ela possa realmente funcionar como um workspace. Para isso, você precisa entrar na pasta do seu workspace usando o comando:

`cd ~/learnbotics_ws/`

e depois vamos compilar a pasta usando o comando:

`catkin_make`

Agora que você já criou seu primeiro workspace, vamos aprender a dizer ao computador que ele é um workspace. Para isso, siga para o [próximo tutorial](https://github.com/leo5on/Learnbotics/wiki/Uma-Conversa-Sobre-o-ROS-%235)!