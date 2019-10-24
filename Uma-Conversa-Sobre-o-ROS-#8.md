# Parte 4: Tutoriais do ROS
Bom, como já dizia o antigo ditado “quem só olha menu passa fome”, vamos colocar a mão na massa com alguns passos e desafios.
## 5ª Etapa: **_Criando um Subscriber_**
Agora gostaria de propor um desafio...

Você acabou de criar seu programa do publisher e tornou-o executável, certo? Que tal você fazer o mesmo para o programa do Subscriber? Fica tranquilo que abaixo você vai encontrar o programa, e se tiver alguma dúvida sobre o passo a passo, você pode sempre retornar a página anterior e revisar como fazê-lo!

* Vamos ao seu programa:

```
#!/usr/bin/env python
import rospy
from std_msgs.msg import String

def callback(data):
    rospy.loginfo(rospy.get_caller_id() + "Estou ouvindo isso: %s", data.data)
    
def subscriber():

    rospy.init_node('listener', anonymous=True)

    rospy.Subscriber("chatter", String, callback)

    rospy.spin()

if __name__ == '__main__':
    subscriber()
```
**Uns pequenos lembretes**:

* Lembre de salvar o seu programa na pasta scripts;
* Lembre de salvar seu programa com o nome _subscriber.py_;
* Não esqueça de torná-lo executável com o comando _chmod +x_;

O próximo passo é fazer isso tudo funcionar pra você ver como as coisas acontecem com o ROS. Então quando estiver pronto, siga para o próximo tutorial!
