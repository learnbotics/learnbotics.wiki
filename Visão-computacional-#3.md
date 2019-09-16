# Desafios com o OpenCV
## Segmentação de cores
Na página [Visão computacional #2](https://github.com/leo5on/Learnbotics/wiki/Vis%C3%A3o-computacional-%232/_edit) apresentamos a você uma imagem curiosa:

* Segmentação de cores
<p align="center">
  <img width="800" height="600" src="https://raw.githubusercontent.com/leo5on/Learnbotics/develop/Images/red.png">
</p>
Vamos apresentar agora como isso foi feito, abaixo segue o código:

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
Este código, em resumo apresenta a segmentação de cores e tratamento de imagens, tudo foi adaptado de [Tutoriais](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_table_of_contents_imgproc/py_table_of_contents_imgproc.html) que podem ser encontrados no OpenCV, não deixe de procurar, seja curioso.

#### Entendendo o código
Não se desespere!! Vamos juntos nesta aventura do conhecimento. 
Perceba que no inicio do código temos os imports, que nada mais são funções para importar bibliotecas. A que devemos prestar atenção por agora é:
```import cv2```
Com esse comando, estamos importando todas as bibliotecas do OpenCV 2.
```
    #Invertendo RGB para BGR
    imagem = cv2.bitwise_not(frame)
    kernel = np.ones((5,5),np.uint8)
```
Na linha 16 a 18 temos esta conversão de RGB para BGR