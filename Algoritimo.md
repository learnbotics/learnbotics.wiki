
# Algoritimo:
  ## a. Definição:
  Algoritmo não é um conceito atrelado somente à computação. Este termo também é bastante usado em outras áreas como engenharia e administração, por exemplo. Desta mesma maneira existem algumas definições:
  * Um procedimento passo a passo para a solução de um problema;
  * Uma sequência detalhada de ações a serem executadas para realizar alguma tarefa.
  
Portanto, um algoritmo é, em resumo, um pacote de ações com determinada ordem de execução. E os algoritmos estão presentes na vida de todas as pessoas, desde as tarefas mais simples às mais complexas; um ótimo exemplo da presença dos algoritmos no cotidiano é este abaixo:
  * **Receita de ovo frito**:
    * Ingredientes:
      * 1 colher (chá) de manteiga ou margarina;
      * 1 ovo;
      * 1 pitada de sal.
    * Modo dDefinição:e preparo:
      * Derreta a manteiga numa frigideira;
      * Dê uma batidinha na casca do ovo e quebre-o sobre a manteiga;
      * Frite o ovo até que a borda fique ligeiramente dourada e a gema cozida;
      * Salgue somente após pronto;
      * Sirva-o.
      
  Ou seja, até a simples receita de como fritar ovo é um algoritmo, pois ela ensina a resolver um problema através de etapas organizadas em uma ordem determinada.
  
  ## b. Fluxograma: 
  Algoritmos podem ser escritos de diversas formas. A receita do ovo frito, por exemplo, está escrita em linguagem natural, porém esta maneira de representar um algoritmo abre margem para ambiguidades, caso não esteja escrita detalhadamente. Outras maneiras de se escrever um algoritmo são as próprias linguagens de programação ou também os pseudocódigos, que seriam a escrita que mais se aproxima da programação.

 Existem também as escritas gráficas, que são a representação de um algoritmo de mais fácil entendimento, pois possibilita enxergar o fluxo da lógica através de imagens. Existem algumas maneiras de representar graficamente um algoritmo, mas a mais utilizada é o fluxograma, devido à leitura e entendimento simples, flexibilidade e da fácil localização dos pontos mais importantes.

Para escrever um fluxograma é necessário utilizar uma simbologia especial, como representado na figura 1.

<br>
</br>

<sub>
<p align="center">
Figura 1: Formas utilizadas em fluxogramas.
</p>
</sub>

<p align="center">
  <img width="460" height="700" src="https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/Figura1.png">
</p>

<sub>
<p align="center">
Fonte: Devmedia - Fluxogramas, diagrama de blocos e de Chapin no desenvolvimento de algoritmos .
</p>
</sub>

<br>
</br>

Para melhor exemplificar o fluxograma, a figura 2 está representado a receita de ovo frito.

<br>
</br>

<sub>
<p align="center">
Figura 2: Fluxograma da receita de ovo frito.
</p>
</sub>

<p align="center">
  <img width="460" height="700" src="https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/Figura2.png">
</p>

<sub>
<p align="center">
Fonte: Elaborada pelo autor.
</p>
</sub>

<br>
</br>

Como pode ser observado no fluxograma, primeiro houve a entrada dos ingredientes – o ovo, a manteiga ou margarina e o sal. E então o processamento dos ingredientes – o derretimento da manteiga, a quebra do ovo e a fritura do ovo até que a borda estivesse ligeiramente dourada e a gema cozida, e, caso não estivesse, que continuasse a fritar. E, por fim, servir o ovo.

Com essa representação é possível visualizar de maneira rápida e fácil cada etapa do algoritmo, assim reduzindo a chance de alguma ambiguidade.


# Lógica de programação:
  ## a. O que é uma variável:

Antes de definir o que é uma variável deve-se entender que computadores têm com uma de suas principais funções a manipulação de informações (Medina, 2006). Um tipo de informação manipulada pelo o computador são os dados, que são informações a ser processadas.

O computador é uma ferramenta e não consegue diferenciar os tipos de dados que existem. Segundo Manzano (2010) os dados podem ser caracterizados em três tipos:
* Numéricos (inteiros e reais);
* Caracteres;
* Lógicos.
Os dados numéricos inteiros são todos os números, positivos ou negativos, excluindo os números fracionários. Por exemplo, têm-se os números 50, -50, 123 etc.

Os dados numéricos reais são todos os números positivos, negativos e fracionários, como os números 4.32, -5.123, 3.14159 etc.

Os dados caracteres são sequências contendo letras, números e símbolos especiais. Geralmente escrita entre aspas (“ ”) ou entre apóstrofos (‘ ’). Como por exemplo “Olá, mundo”, “Meu nome é João”, ‘Moro na rua 13’ etc.

A diferença entre os dados numéricos e os dados caracteres é que os dados numéricos conseguem realizar operações aritméticas; já os dados caracteres não. Por exemplo, 2+2 é igual a 4, mas “2 + 2” não é igual a 4.

Os dados lógicos carregam valores de verdadeiro ou falso, podendo somente representar um dos dois valores. Este tipo de dado é comumente chamado de Booleana.

Sabendo o que são dados e quais os seus tipos, é possível conceituar o que é uma variável. Manzano (2010) descreve variável como tudo que está sujeito a variações, que é instável, incerto e inconsistente. E, a depender do programa com que se está lidando, a quantidade de informação pode ser elevada, e por esta razão, os dados a ser processados são bastante variáveis.

Para um dado se tornar uma variável este precisa ser armazenado num espaço da memória do computador.  Imagine um armário com algumas gavetas, sendo que cada gaveta comporta apenas um item; analogicamente, este armário seria a memória e o item o dado a ser armazenado. Contudo, se este item armazenado em alguma gaveta não for identificado adequadamente, posteriormente, quando for necessário realizar alguma ação sobre ele, o computador não saberá em qual “gaveta” o item está. Assim, não conseguirá realizar a ação.

  ## b. Condicional:
A vida apresenta situações em que é necessário tomar alguma decisão para prosseguir; nos algoritmos não poderia ser diferente. Para haver controle do que está sendo feito no algoritmo e decidir que caminho seguir existem as condicionais.

Em um fluxograma as condicionais são representadas por um losango: ao contrário dos outros blocos, a condicional sempre apresenta dois caminhos de fluxo. No exemplo da receita do ovo frito, por exemplo, a condição da borda estar ligeiramente dourada e a gema cozida são entendidas como condicionais.

<br>
</br>

<sub>
<p align="center">
Figura 3: Condicional da receita do ovo frito.
</p>
</sub>

<p align="center">
  <img width="460" height="400" src="https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/Figura3.png">
</p>

<sub>
<p align="center">
Fonte: Elaborada pelo autor.
</p>
</sub>

<br>
</br>