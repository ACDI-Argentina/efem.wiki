# Análisis y diseño de Giveth y b4H

En este apartado se explica el análisis y diseño de *Giveth* y *b4H* junto con la especificación del estado avance del software de cada uno al comienzo de la construcción de la plataforma de crowdfunding de *El Futuro está en el Monte*.

Se mencionan algunas de la falencias de diseño encontradas durante el análisis.

Se realiza una conclusión sobre cuál herramienta es más apropiada para iniciar el desarrollo de la plataforma de crowdfunding de *El Futuro está en el Monte*.

## Introducción

[Giveth Dapp](https://wiki.giveth.io/dapp) es la plataforma de donaciones base que se analiza para iniciar el módulo de crowdunding de *El Futuro está en el Monte*. La herramienta está solo en mantenimiento, favoreciendo el desarrollo de [Common Stack](https://commonsstack.org/).

La herramienta funciona sobre Ethereum Mainnet, vinculada a la blockchain Rinkeby Testnet a través de un [bridge](https://github.com/Giveth/giveth-bridge) por problemas de escalabilidad. El artículo [Tackling Ethereum scalability issues](https://medium.com/giveth/tackling-ethereum-scalability-issues-29bd700b5060) describe dicho problema.

Giveth cuenta con [configuración para funcionar sobre RSK](https://github.com/Giveth/feathers-giveth#rsk) pero según se inspeccionó en el código de los [repositorios](https://github.com/Giveth), es un trabajo incompleto y que aún requeriría de un bridge, el cual está altamente acoplado a la aplicación. Cabe mencionar que la documentación del bridge describe lo siguiente: *Currently these contracts are a temporary solution until, a more robust bridging system is ready. Both contracts are pausable which will allow use to migrate to a new bridge at a future date.*

El trabajo iniciado sobre RSK se bifurcó en el proyecto [Blockchain 4 Humanity](https://www.b4h.world) a partir de Giveth, con la finalidad de que la dapp funcione de manera nativa con RSK sin requerir de un bridge. Esto fue discutido en la [Giveth Governance Meeting #43](https://wiki.giveth.io/dac/meeting-notes/gov-meeting-43) del 20 de septiembre de 2018. La alternativa de RSK como solución a los problemas de performace se había discutido previamente en la [Giveth Governance Meeting #21](https://wiki.giveth.io/dac/meeting-notes/gov-meeting-21) el 1 de febrero de 2018.

![Giveth fork b4H](images/giveth/giveth-fork-b4H.svg)

## Especificación funcional

La especificación funcional de Giveth y b4H es explicada en la [definición del producto](https://wiki.giveth.io/dapp/product-definition).

Se hicieron pruebas mínimas de los casos de uso descritos en la definición del producto sobre una instalación de la aplicación de b4H. La descripción de dichas pruebas se encuentra en la sección de [Testing](Giveth-testing).

En general, la aplicación cumple con los casos de uso de registración de usuario y creación de DACs, Campaigns y Milestone pero no tiene implementados los casos de uso de donaciones y delegaciones, donde interviene la blockchain, por los motivos que se describirán en las próximas secciones.

## Diseño de Giveth

Se explica la arquitectura y diseño a alto nivel de Giveth, la cual es compartida en la mayoría de los aspectos por b4H.

![Giveth Diseño 1](images/giveth/giveth-disenio-1.svg)

La entrada al sistema se constituye por donaciones de los *Givers*, las cuales salen del sistema como fondos para financiar actividades que son recibidas por los *Recipients*. *Delegates* y *Manager* administran los fondos donados dentro del sistemas. Los *Reviewer* aprueban o rechazan que un trabajo esté completo para poder retirar los fondos.

Una vez que el *Giver* realiza la donación e ingresa los fondos, el sistema internamente los transfiere a las distintas entidades hasta que son retirados por los *Recipients*.

![Giveth Diseño 2](images/giveth/giveth-disenio-2.svg)

Las entidades principales del sistema son las *DAC*, *Campaign* y *Milestone*. Un *Giver* puede donar a cualquiera de estas entidades, pero los fondos únicamente pueden retirarse a través de los *Milestones*.

![Giveth Diseño 3](images/giveth/giveth-disenio-3.svg)

La transferencia interna de un fondo entre entidades constituye un *Pledge*. Dicho *Pledge* posee un propietario, una cadena de delegados (*Delegates*) y opcionalmente un proyecto (*Project*) asignado el cual puede referirse a una *Campaign* o un *Milestone*. El owner refiere a un *PledgeAdmin*, pudiendo ser un *Giver*, *Delegate* o un *Project*. En el siguiente diagrama se visualizan dónde se ubican estas entidades en los distintos layers.

![Giveth Diseño 4](images/giveth/giveth-disenio-4.svg)

Giveth, inicialmente, se constituyó por 4 layers:

- *Application Layer UI*: proporciona los servicios de interacción con los usuarios finales.
- *Application Layer Feathers*: comunica la UI con la base de datos (off-chain). Además, escucha por eventos provenientes de la blockchain (on-chain).
- *Data Layer Off-Chain*: almacena los datos off-chain de la aplicación.
- *Application / Data Layer On-Chain*: blockchain utilizada para almacenar datos y ejecutar funciones a través de smart constracts.

El principal smart contract de Giveth es [LiquidPledging](Giveth-liquid-pledging), el cual mantiene los *Pledges* y la relación entre *PlegdeAdmin* (propietario). Los fondos son almacenados en el smart contract *Vault*.

La relación entre las entidades off-chain y on-chain se visualiza a continuación.

![Giveth Diseño 5](images/giveth/giveth-disenio-5.svg)

Las entidades *Pledge* y *PledgeAdmin* son creadas por el smart contract *LiquidPledging* y se realiza un binding con las entidades off-chain a través de sus identificadores.

Por [problemas de escalabilidad](https://medium.com/giveth/tackling-ethereum-scalability-issues-29bd700b5060) mencionados, Giveth incorporó el uso de una blockchain de Testing, la cual se vincula con la blockchain productiva a través de un [bridge](https://github.com/Giveth/giveth-bridge). Sin entrar en detalles, la arquitectura de Giveth se modificó de la siguiente manera.

![Giveth Diseño 6](images/giveth/giveth-disenio-6.svg)

Como se observa, se agrega el uso de una blockchain de testing, sumado a un componente *Relayer* de *Giveth Bridge* para vincular ambas redes.

### Flujo de creación y donación en Giveth

Giveth requiere del almacenamiento off-chain de la DAC en la base de datos MongoDB, con datos previamente cargados por el usuario y completados con los datos provenientes de la blockchain.

El datos común entre la inserseción y la actualización de la DAC en la base de datos es el *txHash* de la transacción en la blockchain con la cual se agregó el Delegate en el smart contract de LiquidPledging (*liquidPledging.addDelegate*).

A continuación se visualiza el flujo de creación de una DAC.

![Giveth Diseño 7](images/giveth/giveth-disenio-7.svg)

Una vez creada la DAC, en el flujo de donación a esta última se interactúa con el smart contract LiquidPledging nuevamente (*liquidPledging.donate*), especificando la identificación del *Delagate* de la DAC, insertado durante la creación de la DAC.

La donación es insertada en la base de datos MongoDB y actualizada posteriormente con los datos del *Pledge* asociado.

Este flujo de donación se visualiza a continuación.

![Giveth Diseño 8](images/giveth/giveth-disenio-8.svg)

## Diseño de b4H

b4H comparte muchos aspectos de la solución original de Giveth, sin embargo se diferencia en 2 puntos principales:

1. *Layers*: b4H no requiere de dos blockchains. Únicamente necesita la blockchain de RSK.
2. *Binding de datos off-chain, on-chain*: actualmente no se está realizando el binding entre los datos off-chain y lo datos on-chain.

A continuación se visualizan los layers de b4H:

![b4H Diseño 1](images/giveth/b4H-disenio-1.svg)

Como se observa, los layers son similares a la solución inicial de Giveth (sin el bridge), pero en lugar de utilizar Ethereum, utiliza RSK.

En la siguiente figura se observa cómo el binding entre los datos off-chain y on-chain se quitaron, por lo cual la solución está incompleta y no pueden realizarse donaciones.

![b4H Diseño 2](images/giveth/b4H-disenio-2.svg)

### Flujo de creación en b4H 

La creación de la DAC en *b4H* es más simple, puesto que no interactúa con el smart contract de LiquidPledging. Solamente inserta la DAC en la base de datos MongoDB. A continuación se muestra este flujo.

![b4H Diseño 3](images/giveth/b4H-disenio-3.svg)

Cuando se intenta realizar la donación, la Dapp está siguiendo el mismo flujo de donación que en Giveth, pero como la DAC no cuenta con datos provenientes de la blockchain (*Delegate Id*), entonces falla.

## Conclusión

A continuación me mencionan algunas de las ventajas y desventajas de cada solución.

**Giveth**

- Ventajas
    - Mayor comunidad (38 contributors)
    - Mayor mantenimiento en el producto base
    - La solución es completa; permite crear entidades y realizar donaciones.

- Desventajas
    - Requiere de un bridge a una blockchain de testing
    - No está completamente integrada a RSK
    - El producto base está en mantenimiento, priorizando el desarrollo de Common Stack.
    - El smart contract principal, LiquidPledging, no separa los datos de la lógica de negocio por lo que actualización es un problema.

**b4H**

- Ventajas
    - Está integrada de manera nativa a RSK; es una solución más simple.
    - No requiere de un brigde a un blockchain de testing

- Desventajas
    - Menor comunidad (2 contributor principales)
    - Menor mantenimiento. El proyecto no avanza desde julio de 2019.
    - Actualmente no está completa; permite crear entidades pero no realizar donaciones.
    - El smart contract principal, LiquidPledging, no separa los datos de la lógica de negocio por lo que actualización es un problema.

Como uno de los principales RNF de El Futuro está en el Monte es que la plataforma de crowdfunding funcione sobre RSK, se opta por el fork de *Blockchain 4 Humanity* como base de la plataforma, a pesar de contar actualmente con una comunidad más reducida que la original de Giveth. Además, dicha solución no requiere contar con una blockchain de testing.

Para avazar sobre b4H se requiere diseñar una solución que complete el circuito para realizar donaciones y además mejor sus falencias, sobre todo en el diseño del smart contract LiquidPledging.