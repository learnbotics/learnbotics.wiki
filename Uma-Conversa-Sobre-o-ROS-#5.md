# Parte 4: Tutoriais do ROS
Bom, como já dizia o antigo ditado “quem só olha menu passa fome”, vamos colocar a mão na massa com alguns passos e desafios.
## 2ª Etapa: **_Adicionando seu Workspace ao .bashrc_**
Pronto, agora você já tem o seu primeiro Workspace do ROS. Porém, existe um passo fundamental que você deve fazer sempre que criar um novo workspace, que é o ato de dizer ao seu computador (no caso a Raspberry Pi) que aquela pasta é, de fato, um Workspace do ROS. 

Para isso, existe um arquivo no seu computador, chamado .bashrc que funciona como uma “lista” de coisas que seu computador deve fazer, e de lugares que ele deve procurar sempre que você der um comando no terminal. 

Então o que temos que fazer aqui, é adicionar ao final deste arquivo, uma linha que irá apontar à pasta que acabamos de compilar, como um Workspace para o ROS.

* O primeiro passo é abrir o arquivo. Para isso vamos usar uma ferramenta chamada _gedit_. Em uma nova janela do terminal, vamos digitar:

`gedit ./.bashrc `

Isso irá fazer abrir uma janela com um monte de coisas diferentes escritas, não se assuste! É tudo normal.

* O próximo passo é bem simples, temos que ir até a última linha, apertar Enter duas vezes para pular uma linha, e escrever:

`source ~/learnbotics_ws/devel/setup.bash`

* Agora você deve confirmar sua alteração e fechar o seu .bashrc. Para isso, basta salvar o arquivo (ctrl+s) e fechá-lo.

**ATENÇÃO**: Não é recomendado que você altere alguma outra coisa no .bashrc. 

Agora que nosso Workspace já pode ser encontrado, vamos ciar o nosso [primeiro Pacote](https://github.com/leo5on/Learnbotics/wiki/Uma-Conversa-Sobre-o-ROS-%236)!

