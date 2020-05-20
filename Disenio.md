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

Se marca en verde los atributos relacionados a la blockchain.

*Documents*

Los *documents* son identificados por un identificador subrrogado denominado *_id*. Todos los *documents* almacenan datos de auditoría como *createdAt* y *updatedAt*. Los datos que hacen referencia a imágenes almacenan el *CID* de *IPFS*

- *users*: registra todos los usuarios registrados en el sistema. Registra la *address* de la wallet con la cual firmó el mensaje para identificar al usuario. Se almacena su *name*, *email* y *avatar*.

- *dacs*: registra todas las DACs del sistema. Se relaciona con *users* a través del *ownerAddress*, la cual indica desde qué wallet se creó la DAC.


## Smart Contracts

### Liquid Pledging

![EFEM Liquid Pledging](images/liquid-pledging.svg)

## DAC

### Flujo de creación en Giveth 

![EFEM Create DAC Flow - Giveth](images/create-dac-flow-giveth.svg)

### Flujo de creación en b4H 

![EFEM Create DAC Flow - b4H](images/create-dac-flow-b4H.svg)
