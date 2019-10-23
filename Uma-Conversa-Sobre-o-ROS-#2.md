# Parte 2: Conceitos Básicos
Agora que você já tem uma ideia do que é o ROS, de para que ele serve e do potencial que ele tem, vamos aprender e entender alguns conceitos e nomenclaturas internas do funcionamento do ROS. Fique a vontade para voltar e revisar esses conceitos se tiver dúvidas durante os tutoriais.

## **_Framework_**
O ROS é conhecido por ser um Framework de robótica. Mas o que significa isso? Segundo o dicionário Oxford, um Framework é uma estrutura básica cuja função principal é suportar um sistema ou um conceito.

Portanto, o que caracteriza o ROS como um Framework, é que ele está por trás da sustentação do funcionamento do seu robô.

## **_Workspace (Área de Trabalho)_**
Um workspace é, de uma forma direta, uma pasta no seu computador, que irá abrigar todos os arquivos necessários para que o ROS funcione e entenda todos os seus comandos.

## **_Package (Pacote)_**
Voltando a analogia do robô humanoide perseguidor de bolas vermelhas, o seu robô tem que executar principalmente duas tarefas diferentes: a primeira seria identificar a bola, a segunda seria andar.

Quando você trabalha com robótica, um termo comum a ser utilizado é o termo de funcionalidade, nesse caso que estamos discutindo, identificar a bola é uma funcionalidade, andar é uma outra funcionalidade.

Trabalhando com o ROS, é comum que você divida a organização dos arquivos do seu robô por funcionalidades, e a forma de fazer isso é utilizando pacotes.

Um Package nada mais é que uma outra pasta, que ficará dentro do seu workspace, e que irá conter os arquivos necessários para seu robô realizar uma determinada funcionalidade. Os arquivos encontrados em um pacote são organizados da seguinte maneira:
* Pasta Launch : Contém arquivos Launch. (Arquivos launch são arquivos que iniciam diversas aplicações e dependências a partir de um arquivo.)
* Pasta src: Contém arquivos fonte em cpp, python etc.
* CmakeLists.txt: A lista de regras do cmake para compilação;
* Package.xml: Informações e dependências do pacote.

Na imagem abaixo ilustramos alguns dos conceitos que foram apresentados até agora:

![Pacotes_ROS](https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/Diagramas_Ros(1).png)

## **_To Build (Compilar)_**
Compilar é, de um jeito simplificado, preparar os seus arquivos (códigos) para que eles possam ser executados pelo seu computador (ou robô).

## **_Nodes (Nós)_**
Um nó é um “lugar” dentro do ROS que irá abrigar todas as comunicações necessárias para SOMENTE UMA funcionalidade. O que isto quer dizer? Para que você inicie a funcionalidade de ligar a câmera (como o exemplo da imagem acima), você precisará de um nó que irá organizar a comunicação do computador interno do robô com a câmera. Para iniciar a funcionalidade de identificar a bola, é indicado que você utilize um novo nó, para a funcionalidade de mexer os braços um novo nó, e assim por diante.

## **_Topic (Tópico)_**
Um tópico é uma “sala” dentro de um nó, onde dentro deste tópico estão todos os dados que o seu sensor coloca a disposição do computador central do seu robô. Por exemplo, no caso do nosso humanoide, as imagens captadas pela câmera estarão disponíveis dentro de um tópico só delas para que o computador do seu robô possa acessá-las e tentar buscar a bola dentro delas. Os seus motores por exemplo, eles podem fornecer a informação da posição deles, ou seja, cada motor precisará de um tópico seu para que sua informação esteja disponível e não ocorra confusão com as informações de outros dos motores.

## **_ROS Messages (Mensagens do ROS)_**
As mensagens são as informações presentes em um tópico. Por exemplo, no caso da câmera novamente, as mensagens presentes no tópico seriam os dados que compõem as imagens da câmera.

É importante mencionar aqui, que cada tópico pode abrigar APENAS UM TIPO de mensagem, e que existem diversos tipos de ROS Messages. Mas não se preocupe, mais adiante você irá ter contato com alguns desses tipos, o que irá ajudar a entender.

## **_Publisher_**
Utilizar um Publisher (ou publicar) é o ato de você enviar uma mensagem do seu sensor para o tópico que irá disponibilizá-la para que o computador possa ler essa informação e executar alguma ação com base nela.

## **_Subscriber_**
Semelhante ao Publisher, utilizar um Subscriber é o ato de você ler as mensagens que estão disponíveis nos tópicos, em uma linguagem que seu computador possa processar.

Bom, agora que você já sabe como alguém que usa o ROS conversa, vamos [entender como o ROS funciona](https://github.com/leo5on/Learnbotics/wiki/Uma-Conversa-Sobre-o-ROS-%233).
