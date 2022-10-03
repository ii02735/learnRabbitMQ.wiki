# Un système basé sur les messages

RabbitMQ est un logiciel pouvant être utilisé dans la **communication inter-système** via des **messages**.

## L'inconvénient de RPC

L'une des alternatives à un échange avec des messages, est **RPC** (*Remote Procedure Call*).

Mais cela présente un inconvénient majeur : la communication se fait en **synchrone**, car **l'émetteur DOIT connaître son destinataire**.
Et si **les informations du destinataire changent (nom de domaine, IP)**, ces changements **doivent se répercuter** sur l'émetteur.

![image](https://user-images.githubusercontent.com/33719388/193657059-cdc25ea3-c196-4fa6-8f3a-3ef2cd1fe1a8.png)

## L'atout par rapport à RPC

Une communication par message présente différents avantages : 

- L'émetteur doit **juste connaître** la localisation du ***message broker*** (= celui qui est chargé d'emporter et de délivrer les messages, on parle alors d'un *courtier de messages*)

- Il est possible de configurer **plusieurs receveurs**

- L'ajout de receveurs **n'impacte pas l'émetteur**

- Un système de FIFO (*queueing*) : si les messages n'ont pas pu être délivrés, ils sont conservés dans une file d'attente (souvent en **mémoire**)

- Une architecture **découplée** : comme les services ne dépendent plus de l'émetteur, ils peuvent fonctionner de manière indépendante et découplée (à la manière des *micro-services*)

![image](https://user-images.githubusercontent.com/33719388/193656687-fc36b90d-3b69-468c-afa3-fb8f669cdabe.png)

## Des inconvénients

Comme on passe par un **système intérmédiaire** pour transmettre des informations à d'autres systèmes, cela procure différents inconvénients : 

- Une communication **asynchrone** : l'émetteur **ne saura pas immédiatement** si le receveur aura reçu le message

- Criticité dans l'architecture : la mise en place de ce système de message, joue un rôle crucial dans l'architecture de la solution. C'est grâce à lui / à cause de lui, que les différents autres briques peuvent coopérer. Sans ce système, la coopération entre les différentes briques ne peut y avoir lieu

- Une augmentation **du trafic réseau**