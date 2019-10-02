# Desafios com o OpenCV
## Segmentação de cores
Na página [Visão computacional #2](https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%232/_edit) apresentamos a você uma imagem curiosa:

* Segmentação de cores
<p align="center">
  <img width="800" height="600" src="https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/red.png">
</p>


Esta imagem esta segmentada em **quatro** janelas, que vamos identificar de 1 a 4 da esquerda para a direita! Vamos apresentar o código agora, **não** se desespere, mais abaixo há a **explicação detalhada** de cada linha! Segue o código:

```
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import sys
import numpy as np
import cv2


#Função para capturar a imagem da webcam
cap = cv2.VideoCapture(0) 

while(True):
    #Pegando cada frame proveniente da imagem da webcam
    _, frame = cap.read()

    #Invertendo RGB para BGR
    imagem = cv2.bitwise_not(frame)
    kernel = np.ones((5,5),np.uint8)

    # Convertendo BGR para HSV
    hsv = cv2.cvtColor(imagem, cv2.COLOR_BGR2HSV) 

    # Definindo o range da cor vermelha em HSV
    lower_red = np.array([80,70,50]) #Menor valor
    upper_red = np.array([90,255,255]) #Maior valor

    #Identificação e segmentação de edges
    edges = cv2.Canny(frame,100,200)

    # Threshold de HSV para apenas pegar vermelho
    mask = cv2.inRange(hsv, lower_red, upper_red)

    #Utilização de tratamento de imagem - Opening
    opening =cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
    opening2 = cv2.morphologyEx(opening, cv2.MORPH_OPEN, kernel)

    #Utilização de tratamento de imagem - Closing
    closing = cv2.morphologyEx(opening2, cv2.MORPH_CLOSE, kernel)

    # Retornando imagem com pixels que não são zero
    res = cv2.bitwise_and(frame,frame, mask= closing)
    
    # Mostrando a imagem em uma janela
    cv2.imshow('edges',edges) 
    # Mostrando a imagem em uma janela
    cv2.imshow('frame',frame)
    # Mostrando a imagem em uma janela
    cv2.imshow('mask', mask)
    # Mostrando a imagem em uma janela
    cv2.imshow('res',res)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Quando tudo estiver finalizado, libere a captura de imagem
cap.release()
cv2.destroyAllWindows()

```
Este código, em resumo apresenta a **segmentação de cores e tratamento de imagens**, tudo foi adaptado de [Tutoriais](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_table_of_contents_imgproc/py_table_of_contents_imgproc.html) que podem ser encontrados no OpenCV, não deixe de procurar, **seja curioso.**

### Entendendo o código
Não se desespere!! Vamos juntos nesta aventura do conhecimento. 
Perceba que no inicio do código temos os imports, que nada mais são funções para **importar bibliotecas**. A que devemos prestar atenção por agora é:
```import cv2```
Com esse comando, estamos importando todas as bibliotecas do OpenCV 2.
```
    #Invertendo RGB para BGR
    imagem = cv2.bitwise_not(frame)
    kernel = np.ones((5,5),np.uint8)
```
Acima temos esta conversão de RGB (_Red, Green, Blue_) para BGR (_Blue, Green, Red_), você se lembra que as câmeras RGB **enxergam** o mundo com estas três cores? O OpenCV utiliza o formato BGR, por isso, precisamos converter para este formato.

```
    # Convertendo BGR para HSV
    hsv = cv2.cvtColor(imagem, cv2.COLOR_BGR2HSV) 
``` 
Acima encontramos uma conversão de BGR para HSV  (_hue, saturation, value_), "UÉ, O OPENCV NÃO TRABALHA APENAS COM BGR?", **não** isso é um conceito falho. Eles trabalham com BGR pois quando lançaram o OpenCV a grande maioria das câmeras utilizavam BGR. Por vários motivos (~ se quiser se aprofundar, dê uma pesquisada~), para a identificação da cor vermelha, é melhor se trabalhar com HSV, por ser tornar mais fácil a **identificação** da cor.

```     
    # Definindo o range da cor vermelha em HSV
    lower_red = np.array([80,70,50]) #Menor valor
    upper_red = np.array([90,255,255]) #Maior valor

```
Nas linhas acima estamos definindo o range de cor vermelha. **Ficou meio confuso né?** Vamos lá: Quando unimos azul e amarelo temos verde, certo? É quase o mesmo principio que estamos utilizando. Cada pixel da imagem tem um valor de Azul, Verde e Vermelho (BGR), porém, lembre-se que estamos trabalhando com HSV, então cada pixel tem um valor de Hue, Saturation e Value. 

```
    #Identificação e segmentação de edges
    edges = cv2.Canny(frame,100,200)
```
A função ```cv2.Canny```, esta função **identifica** e **segmenta** os _edges_ (arestas), o resultado disso pode ser visto na janela 02. Caso queira se aprofundar mais, segue o [link dos tutoriais](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_contours/py_contours_begin/py_contours_begin.html).
```
    # Threshold de HSV para apenas pegar vermelho
    mask = cv2.inRange(hsv, lower_red, upper_red)
```
A função ```cv2.inRange``` que aplica os ranges que **escolhemos** na imagem segmentando assim apenas o vermelho.
 
```
    #Utilização de tratamento de imagem - Opening
    opening =cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
    opening2 = cv2.morphologyEx(opening, cv2.MORPH_OPEN, kernel)

    #Utilização de tratamento de imagem - Closing
    closing = cv2.morphologyEx(opening2, cv2.MORPH_CLOSE, kernel)
```
Acima temos aplicações de tratamento de imagem, não vamos comentar muito sobre isso por conter métodos avançados, caso queira se aprofundar, segue o [link](https://docs.opencv.org/trunk/d9/d61/tutorial_py_morphological_ops.html).
### Rodando o código
Vamos colocar para funcionar? Faça uma cópia do programa e salve como redfilter.py no seu workspace.
**Se lembre de dar o comando para torna-lo executável:**
```
chmod +x redfilter.py
``` 
Para rodar, apenas escreva:
``` python redfilter.py```

**Funcionou?** Caso aconteça algum imprevisto, lembre-se, pesquise!

## Agora você exercitando:
Agora que você já sabe segmentar a cor vermelha, tente com outras cores! **Como dica**, tente procurar outros exemplos na internet, se lembre dos links que disponibilizamos aqui!
## Conclusão:
Você teve uma breve apresentação sobre o OpenCV e uma das suas **muitas** aplicações, (próximo tutorial)[https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%234] vamos apresentar **ARUCOS** e como identificá-los! Eles serão importantes para o desafio final, fique ligado!


