# Diseño

En este apartado se describen los aspectos de diseño de la plataforma de Crowdfunding.

## Visión general de la arquitectura

![EFEM Arquitecture Overview](images/architecture-overview.svg)

Como se observa, el usuario se conecta a una aplicación web desentralizada (Dapp), la cual interactúa con Feathers y con la blockchain de RSK para el almacenamiento de datos on-chain.

Feathers utiliza una base de datos MongoDB para almacenar datos del usuario y cache de datos de la blockchain RSK y con IPFS para almacenar archivos.

La blockchain de RSK es donde se ejecutan los smart contracts de la aplicación.

## Esquema de base de datos

El sistema utiliza una base de datos MongoDB. A continuación se presenta el esquema:

![EFEM Database Schema](images/database/schema.svg)

Se marca en azul los atributos relacionados a la blockchain.

*Documents*

Los *documents* son identificados por un identificador subrrogado denominado *_id*. Todos los *documents* almacenan datos de auditoría como *createdAt* y *updatedAt*. Los datos que hacen referencia a imágenes almacenan el *CID* de *IPFS*

- *users*: registra todos los usuarios registrados en el sistema. Registra la *address* de la wallet con la cual firmó el mensaje para identificar al usuario. Se almacena su *name*, *email* y *avatar*.

- *dacs*: registra todas las DACs del sistema. Se relaciona con *users* a través del *ownerAddress*, la cual indica desde qué wallet se creó la DAC.

- *campaigns*: registra todas las Campaigns del sistema. Se relaciona con *users* a través del *reviewerAddress*, la cual indica el usuario revisor.

- *milestones*: registra todos los Milestones del sistema. Cada regitro está vinculado a una Campaing a través de *campaingId*. Se relaciona con *users* a través de:
    - *ownerAddress*: Milestone Manager
    - *reviewerAddress*: Milestone Reviewer
    - *recipientAddress*: Recipient
    - *campaignReviewerAddress*: Reviewer de la Campaign asociada. **Averiguar por qué está redundante, ya que este dato podría obtenerse desde campaigns.reviewerAddress.**

- *conversionrates*: registra todas las cotizaciones del Ether en las distintas monedas Fiat.

## Smart Contracts

En esta sección de describen los principales smart contracts utilizados en el sistema.

### Liquid Pledging

Permite la distribución de los fondos, conservando la propiedad de los mismos sobre los donantes originales.

A partir de los *Admins (Giver, Delegate, Project)* se crean los compromisos de pagos, denominados *Pledges*. Los *Pledges* pueden ser tranferidos entre los distintos *Admins* registrados.
Los fondos entrantes (donaciones) al sistema se almacenan en el contrato *Vault*, el cual lleva registro de todos los pagos y sus estados. Los pagos son registrados como un lista de *Payment*. La salida de los fondos es descontada del *Vault*.

A continuación se visualizan las entidades más importantes del contrato:

![EFEM Liquid Pledging - Entities](images/smart-contract/liquid-pledging-entities.svg)

El siguiente diagrama presenta todos los componentes del contrato que implementan el comportamiento del mismo.

![EFEM Liquid Pledging - Components](images/smart-contract/liquid-pledging-components.svg)

El código del contrato puede obtenerse desde [aquí](https://github.com/Giveth/liquidpledging).

## DAC

### Flujo de creación y donación en Giveth

Giveth requiere del almacenamiento off-chain de la DAC en la base de datos MongoDB, con datos previamente cargados por el usuario y completados con los datos provenientes de la blockchain.

El datos común entre la inserseción y la actualización de la DAC en la base de datos es el *txHash* de la transacción en la blockchain con la cual se agregó el Delegate en el smart contract de LiquidPledging (*liquidPledging.addDelegate*).

A continuación se visualiza el flujo de creación de una DAC.

![EFEM Create DAC Flow - Giveth](images/create-dac-flow-giveth.svg)

Una vez creada la DAC, en el flujo de donación a esta última se interactúa con el smart contract LiquidPledging nuevamente (*liquidPledging.donate*), especificando la identificación del *Delagate* de la DAC, insertado durante la creación de la DAC.

La donación es insertada en la base de datos MongoDB y actualizada posteriormente con los datos del *Pledge* asociado.

Este flujo de donación se visualiza a continuación.

![EFEM Donate DAC Flow - Giveth](images/donate-dac-flow-giveth.svg)

### Flujo de creación en b4H 

La creación de la DAC en *b4H* es más simple, puesto que no interactúa con el smart contract de LiquidPledging. Solamente inserta la DAC en la base de datos MongoDB. A continuación se muestra este flujo.

![EFEM Create DAC Flow - b4H](images/create-dac-flow-b4H.svg)

Cuando se intenta realizar la donación, la Dapp está siguiendo el mismo flujo de donación que en Giveth, pero como la DAC no cuenta con datos provenientes de la blockchain (*Delegate Id*), entonces falla.