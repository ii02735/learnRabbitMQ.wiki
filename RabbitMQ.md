# Un système basé sur les messages

RabbitMQ est un logiciel pouvant être utilisé dans la **communication inter-système** via des **messages**.

## L'inconvénient de RPC

L'une des alternatives à un échange avec des messages, est **RPC** (*Remote Procedure Call*).

Mais cela présente un inconvénient majeur : la communication se fait en **synchrone**, car **l'émetteur DOIT connaître son destinataire**.
Et si **les informations du destinataire changent (nom de domaine, IP)**, ces changements **doivent se répercuter** sur l'émetteur.

## L'atout par rapport à RPC

Une communication par message présente différents avantages : 

- L'émetteur doit **juste connaître** la localisation du ***message broker*** (= celui qui est chargé d'emporter et de délivrer les messages, on parle alors d'un *courtier de messages*)

- Il est possible de configurer **plusieurs receveurs**

- L'ajout de receveurs **n'impacte pas l'émetteur**

- Un système de FIFO (*queueing*) : si les messages n'ont pas pu être délivrés, ils sont conservés dans une file d'attente (souvent en **mémoire**)