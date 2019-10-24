# Parte 4: Tutoriais do ROS
Bom, como já dizia o antigo ditado “quem só olha menu passa fome”, vamos colocar a mão na massa com alguns passos e desafios.
## 3ª Etapa: **_Criando nosso primeiro Package_**
Agora que você já criou e compilou o seu Workspace, o próximo passo é criar um Package que irá abrigar alguma das funcionalidades do seu robô.

* Primeira etapa é ir para o seu Workspace, então para isso vamos abrir um novo terminal, e digitar o seguinte comando:

`cd learnbotics_ws`

Você entrou no seu workspace do ROS. Nele teremos três subpastas básicas: src, devel e build. Se quiser vê-las, só usar o comando:

`ls`

O diretório src contém todos os pacotes criados. Sempre que você quiser criar um novo pacote, você **precisa** estar nesta pasta.

* Para acessar essa pasta, vamos usar o comando:

`cd src`

* Com isso estamos prontos para criar o nosso primeiro package! Para cria-lo, escreva no terminal o seguinte comando:

`catkin_create_pkg tutorial_de_robotica rospy std_msgs`

Isso irá criar um novo pacote, com alguns arquivos internamente, porém antes, vamos entender o comando catkin_create_pkg.

O  comando acima tem a seguinte estrutura: catkin_create_pkg < nome_do_pkg> < dependencias_do_pkg>, o nome_do_pkg é exatamente o que parece, o nome do seu pacote, já as dependencias_do_pkg são os nomes de outros pacotes do ROS que seu pacote depende, ou seja, você precisa dizer do que o seu pacote vai precisar para funcionar. Nosso pacote de robótica atualmente depende de dois pacotes, o rospy e o std_msgs, que são os pacotes básicos para serem utilizados programação em Python e comunicação interna entre nós do ROS.

Depois de criado seu pacote, para utilizá-lo, você precisa ainda compilar o seu novo pacote.

* Para isso devemos voltar para a parte principal do nosso workspace, o diretório learnbotics_ws e usar o comando catkin_make como fizemos para montar nosso workspace. _Que tal você tentar fazer isso sozinho como um desafio_?

**ATENÇÃO**: Sempre depois de criar um novo pacote, antes de utilizá-lo, você **deve** compilar o seu workspace de novo! Vale lembrar também que o comando catkin_make só deve ser chamado na pasta geral do seu Workspace.

Agora que criamos o nosso primeiro pacote, vamos lá criar o nosso [primeiro script](https://github.com/leo5on/Learnbotics/wiki/Uma-Conversa-Sobre-o-ROS-%237)!
