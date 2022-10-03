# Plusieurs protocoles supportés

RabbitMQ supporte plusieurs **protocoles d'échange** : 

- **AMQP 0.9.1** (Advanced Message Queuing Protocol v0.9.1)

- **STOMP** (Simple Text Oriented Message Protocol)

- **MQTT** (Message Queuing Telemtry Transport)

- **AMQP 1.0** (Advanced Message Queuing Protocol v1)

Parmi tous ces protocoles, **AMQP 0.9.1** est celui qui est le plus utilisé, et le plus compatible.

Il faut savoir que les messages échangés à partir de AMQP, sont traduits **en format binaire**.

# Structure d'un message en AMQP

À l'instar de d'autres protocoles, comme HTTP ou SOAP, AMQP possède différentes informations qui **structurent un message**.
Il faut savoir **qu'un message en AMQP** est composé de plusieurs couches / *frames*.

## Composition d'une frame

![image](https://user-images.githubusercontent.com/33719388/193660298-493d4199-0563-4cd6-8609-a106a2e26ccd.png)

Une frame possède, sur plusieurs bytes, les informations suivantes : 

- Sur le premier byte, l'information sur le **type du frame** : comme un message est découpé en frame, chaque frame doit avoir une information qui explique ce qu'elle possède : 

  - Le type **METHOD** : qui explique l'action qui a été réalisée pour l'envoi du message
  - Le type **HEADER** : une métadonnée du contenu qui a été envoyé (en HTTP, on peut en retrouver plusieurs : le type de contenu, la taille etc.)
  - Le type **BODY** : qui explique que la frame va contenir données du **payload**, au format binaire
  - Le type **HEARTBEAT** : qui décrit **l'état** de l'émetteur

En fonction du type de frame, le **contenu du payload** sera différent.

- Sur le second byte, l'information sur le **channel** : il s'agit d'une connexion **établie entre le client et le message broker**, et cette information est utilisée pour assurer de multiples envoi de messages, sur des **threads indépendants** par exemple. Un thread aura son propre channel.

- Sur le troisième byte, **la taille du payload**

- Sur **plusieurs bytes (en fonction de la taille du payload), la donnée du payload** (en binaire)

- Sur le **dernier byte**, une information qui **clore le frame**

Comme décrit ci-dessus, un message **est composé de plusieurs frames**, un message aura la structure finale suivante : 

![image](https://user-images.githubusercontent.com/33719388/193663533-072a97fd-dd86-40da-a712-9affbed90bfe.png)