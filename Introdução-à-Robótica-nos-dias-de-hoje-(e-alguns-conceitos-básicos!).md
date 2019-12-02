# O que é percepção:

Para a neurociência, a percepção refere-se à capacidade de associar automaticamente as informações sensoriais à memória e à cognição de tal maneira a gerar conceitos sobre o mundo e orientar os comportamentos. Comparativamente, o robô associa os dados “sensoriais” obtidos através dos sensores aos controladores para que possam ser processados e interpretados, dando assim, a capacidade de percepção aos robôs.
Atualmente, existem diversos sensores que são utilizados, dentre eles: LIDAR, câmeras, IMU, sensores de temperatura, umidade etc. A capacidade de conectar uma ação a partir da percepção de mundo é tarefa do controle, o qual pode emitir comandos de execução para os atuadores a partir das leituras dos sensores. Um exemplo prático disso é o ser humano: quando uma pessoa bate o dedinho do pé, instantaneamente, as terminações nervosas (sensores) emitirão sinais ao cérebro (controle), que por sua vez, emitirá um sinal para os músculos (atuadores) se moverem a fim de interromper a sensação dolorosa.

# O que é visão computacional:

A visão computacional é a tentativa de simular a visão biológica, o que se torna em um assunto extremamente complexo. Para simplificar pode-se comparar as funcionalidades básicas dos dois tipo de visão, que são:
Fonte de radiação: sem a emissão de radiação nada pode ser observado ou processado.
Câmera: dispositivo que captura a radiação emitida.
Sensor: dispositivo que converte a radiação capturada em sinal apropriado para o processamento.
Unidade de processamento: dispositivo que processa os sinais convertidos extraindo informações adequadas para a medição do objeto e categorizá-las em classes.
Atuadores: utilização as informações processadas para realizar alguma ação.

Após esclarecidas as principais funções básicas da visão, também é necessário entender que a visão computacional não é somente o processamento de imagens. O processamento de imagens recebe uma imagem como entrada, e como saída tem-se um conjunto de valores numéricos que podem ou não formar outra imagem. Já a visão computacional é a busca de simular a visão humana, em que a entrada é uma imagem, e a saída é a interpretação dela. 
Diversos autores escrevem que não existe uma fronteira bem definida entre o processamento de imagens e a visão computacional. Porém é possível dividir o caminho entre o processamento de imagem e a visão computacional em três partes: nível baixo, nível médio e nível alto. O nível baixo é de processos primitivos, como pré-processamento de imagem para redução de ruídos, aprimoramento de contraste e nitidez da imagem. Já o nível médio é caracterizado por processos que têm como entrada imagens, mas a saída do processamento são atributos extraídos da imagem, como arestas, contornos e identificação de objetos. O nível alto trata-se dos processos que interpretam um conjunto de objetos reconhecidos na imagem, desta maneira, realizando funções cognitivas que geralmente são associadas à visão biológica.
As aplicações da visão computacional são bastante amplas, e pode ser usada desde para o aumento da produtividade de uma linha de produção através da rápida inspeção, até para que robôs possam compreender seus arredores. Um bom exemplo da utilização da visão computacional é nos veículos autônomos, em câmeras, como podem ser vistos na Figura 01, são utilizadas em conjunto com outros tipos de sensores para possibilitar que o automóvel utilize o piloto automático. 

<sub>
<p align="center">
Figura 01: Visão da câmera - Piloto automático.
</p>
</sub>

<p align="center">
  <img width="600" height="350" src="https://i.imgur.com/aA7Lodx.jpg">
</p>

# O que são navegação e mapeamento:

Para que um robô móvel seja autônomo, deve ser capaz de perceber o ambiente à sua volta para que assim possa decidir sobre qual a melhor ação a ser tomada e realizá-la com o menor erro possível. Desta maneira, um das funções fundamentais do robô a fim de alcançar seu objetivo, tanto em ambientes externos quanto em ambientes internos, é a aquisição de informações do ambiente em que está localizado através da construção de mapas do local. Os mapas utilizados para navegação dos robôs podem ser classificados, de acordo com sua estrutura, em dois tipos:
* Topológicos: modelo que representa o ambiente por meio de conexão entre pontos de referência. A representação pode ser feita por meio de grafos onde os vértices representam os locais e as arestas representam o caminho entre os locais, como pode ser visto na figura 02. Porém esse tipo de representação é pobre em detalhes do ambiente físico.
<sub>
<p align="center">
Figura 02: Mapa topológico de um layout de escritório.
</p>
</sub>
<p align="center">
  <img width="400" height="250" src="https://i.imgur.com/GdjjBid.png">
</p>
* Métricos: modelo que representa o ambiente físico em detalhes. A representação do ambiente é normalmente feita através de um plano dividido em células de tamanhos iguais, que também é chamada de grade, que pode ser visto na figura 03. Desta maneira, cada célula representa uma parte do espaço físico.
<sub>
<p align="center">
Figura 03: Grade regular.
</p>
</sub>
<p align="center">
  <img width="400" height="250" src="https://i.imgur.com/Su9g3uK.png">
</p>

## Pronto para a próxima parte?
[Conteito de algoritimo](https://github.com/leo5on/Learnbotics/wiki/Algoritimo)