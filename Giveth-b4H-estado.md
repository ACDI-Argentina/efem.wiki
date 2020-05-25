# Estado de Giveth y b4H

En este apartado se explica cuál es el estado avance del software de *Giveth* y *b4H* al comienzo de la construcción de la plataforma de crowdfunding de *El Futuro está en el Monte*.

Se mencionan algunas de la falencias de diseño encontras durante el análisis del estado.

## Relación entre Giveth y b4H

*b4H* es un fork de Giveth.

## Especificación funcional

La especificación funcional de Giveth y b4H es explicada en la [definición del producto](https://wiki.giveth.io/dapp/product-definition).

Se hicieron pruebas mínimas de los casos de uso descritos en la definición del producto sobre una instalación de la aplicación de b4H. La descripción de dichas pruebas se encuentra en la sección de [Testing](Testing).

En general, la aplicación cumple con los casos de uso registración de usuario y creación de DACs, Campaigns y Milestone pero no tiene implementados los casos de uso de donaciones y delegaciones, donde interviene la blockchain, por los motivos que se describirán en las próximas secciones.

## Arquitectura de Giveth

Se explica la arquitectura a alto nivel de Giveth, la cual es comportida en la mayoría de los aspectos por b4H.

![Giveth Arquitectura 1](images/giveth-arquitectura-1.svg)

La entrada al sistema se constituye por donaciones de los *Givers*, las cuales salen del sistema como fondos para financiar actividades que son recibidas por los *Recipients*. *Delegates* y *Manager* administran los fondos donados dentro del sistemas.

Una vez que el *Giver* realiza la donación e ingresa los fondos, el sistema internamente los transfiere a las distintas entidades hasta que son retirados por los *Recipients*.

![Giveth Arquitectura 2](images/giveth-arquitectura-2.svg)

Las entidades principales del sistema son las *DAC*, *Campaign* y *Milestone*. Un *Giver* puede donar a cualquiera de estas entidades, pero los fondos únicamente puede retirarse a través de los *Milestones*.

![Giveth Arquitectura 3](images/giveth-arquitectura-3.svg)

La transferencia interna de un fondo entre entidades constituye un *Pledge*. Dicho *Pledge* posee un propietario, una cadena de delegados (*Delegates*) y opcionalmente un proyecto (*Project*) asignado el cual puede referirse a una *Campaign* o un *Milestone*. El owner refiere a un *PledgeAdmin*, pudiendo ser un *Giver*, *Delegate* o un *Project*. En el siguiente diagrama se visualizan dónde se ubican estas entidades en los distintos layers.

![Giveth Arquitectura 4](images/giveth-arquitectura-4.svg)

Giveth se constituye por 4 layers:

- Application Layer UI: proporciona los servicios de interacción con los usuarios finales.
- Application Layer Feathers: comunica la UI con la base de datos (off-chain). Además, escucha por evento provenientes de la blockchain (on-chain).
- Data Layer Off-chain: almacena los datos off-chain de la aplicación.
- Application / Data Layer On-chain: blockchain utilizada para almacenar datos y ejecutar funciones a través de smart constracts.