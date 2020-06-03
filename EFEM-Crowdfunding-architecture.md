# Arquitectura de EFEM Crowdfunding

Se explica la arquitectura y diseño de alto nivel de *EFEM Crowdfunding*, el cual parte del diseño de *Giveth* y *b4H* detallados en la sección de [análisis y diseño de Giveth y b4H](Giveth-b4H-architecture).

La definición y especificación funcional de *EFEM Crowdfunding* son tratados en la [definición del producto](EFEM-Crowdfunding-definition). Se según se describe, el sistema cuenta con las siguientes entradas y salidas.

![EFEM Crowdfunding - Design 1](images/design/efem-crowdfunding-design-1.svg)

<a name="efem-crowdfunding-design-1">Figura 1</a>: **Contexto del sistema**

La entrada al sistema de crowdfunding se constituye por donaciones de los *Givers*, las cuales salen del sistema como fondos para financiar actividades que son recibidas por los *Recipients*. *Delegates* y *Manager* administran los fondos donados dentro del sistemas. Los *Reviewer* aprueban o rechazan que un trabajo esté completo para poder retirar los fondos.

Una vez que el *Giver* realiza la donación e ingresa los fondos, el sistema internamente los transfiere a las distintas entidades hasta que son retirados por los *Recipients*.

![EFEM Crowdfunding - Design 2](images/design/efem-crowdfunding-design-2.svg)

<a name="efem-crowdfunding-design-2">Figura 2</a>: **Funcionalidades principales de alto nivel**

Las entidades principales del sistema son las *DAC*, *Campaign* y *Milestone* como se describió en la definición del producto. Un *Giver* puede donar a cualquiera de estas entidades, pero los fondos únicamente pueden retirarse a través de los *Milestones*.

![EFEM Crowdfunding - Design 3](images/design/efem-crowdfunding-design-3.svg)

<a name="efem-crowdfunding-design-3">Figura 3</a>: **Transferencia interna de fondos**

Cada entidad cuenta con un presupuesto (*Butget*) el cual puede ser modificado a través de la trasnferencia internas de fondos.

![EFEM Crowdfunding - Design 4](images/design/efem-crowdfunding-design-4.svg)

<a name="efem-crowdfunding-design-4">Figura 4</a>: **Leyers de la aplicación**

EFEM Crowdfunding se constituye de 4 layers:

- *Application Layer UI*: permite al usuario final interactuar con la plataforma de manera on-line. Además, ésta se comunica con los smart contracts en blockchain de RSK.
- *Application Layer Feathers*: comunica la UI con la base de datos (off-chain), principalmente para la gestión de usuarios.
- *Data Layer Off-Chain Mongo DB*: almacena los datos off-chain de la aplicación.
- *Data Layer Off-Chain IPFS*: almacena los archivos off-chain de la aplicación.
- *Application / Data Layer On-Chain*: blockchain [RSK](https://www.rsk.co) utilizada para almacenar datos y ejecutar funciones a través de smart constracts.

El principal smart contract de EFEM Crowdfunding es el [Crowdfunding Smart Contract](EFEM-Crowdfunding-contract), el cual mantiene las donaciones y los presupuestos de las entidades DACs, Campaigns y Milestones.

## Flujo de creación y donación en EFEM Crowdfunding

A continuación se visualiza el flujo de creación de una DAC.

![EFEM Crowdfunding - Design 5](images/design/efem-crowdfunding-design-5.svg)

<a name="efem-crowdfunding-design-5">Figura 5</a>: **Flujo de creación de una DAC**

La DAC es creada por un usuario registrado a través de la Dapp que se comunica con IPFS para subir la imágen representativa y obtener el CID de la misma. Una vez que se tienen todos los datos de la DAC, incluido el CID de la imágen, los mismos son enviados al [DacCrowdfunding Smart Contract](EFEM-Crowdfunding-contract) para crear la DAC en la Blockchain de RSK.

Una vez que la transacción es confirmada, se actualizan los datos en Dapp para presentar al usuario que la DAC ha sido creada en la Blockchain. Este procesamiento se realiza vinculando el txHash devuelto por la transacción y el txHash del evento de creación de la DAC.

Una vez creada la DAC, se puede donar fondos a la misma como se muestra a continuación.

![EFEM Crowdfunding - Design 6](images/design/efem-crowdfunding-design-6.svg)

<a name="efem-crowdfunding-design-6">Figura 6</a>: **Flujo de donación a una DAC**

El Giver realiza la donación a través de Dapp, la cual invoca al [Crowdfunding Smart Contract](EFEM-Crowdfunding-contract) con la identificación de la DAC (entityId) a la cual se hace la donación, el token y el monto.

Una vez que la transacción es confirmada, se actualizan los datos en Dapp para presentar al usuario que la donación ha sido confirmada en la Blockchain. Este procesamiento se realiza vinculando el txHash devuelto por la transacción y el txHash del evento de donación a la DAC.

El flujo de creación y donación para las Campaign y Milestones es análogo al presentado para las DACs.

## Diferencias en el diseño con Giveth y b4H

A partir del análisis del diseño de Giveth y b4H, se realizó el diseño que aquí se documenta el cual se diferencia principalmente en los siguientes puntos:

- *No necesita un bridge*: la plataforma no requiere de un bridge y funciona directamente sobre la blockchain de RSK.
- *Datos On-Chain y Off-Chain*: se mantiene el esquema de DACs, campaigns, milestones, donaciones y presupuestos on-chain, sin cache en Feathers. Esto contribuye a la integridad y disponibilidad de los datos, a la vez que garantiza transparencia en el manejo de fondos. Por confidencialidad, los datos de los usuarios se mantienen off-chain al igual que las soluciones de base.
- *Cantidad de smart contracts fija*: el manejo de los fondos en la blockchain se realiza a través de una cantidad fija de smart contracts según se describe en [aquí](EFEM-Crowdfunding-contract), a diferencia de Giveth que requiere del deploy de un smart contract por cada campaign y milestone. Esto reduce el costo por el uso de la plataforma y por tanto incrementa su escalabilidad.
