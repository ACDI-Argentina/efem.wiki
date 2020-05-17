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

*Documents*

- *users*: registra todos los usuarios registrados en el sistema. Se los identifica por un *_id* subrrogado y la *address* de la wallet con la cual firmó el mensaje para identificarlo. Se almacena su *name*, *email* y *avatar*. El *avatar* contiene el *CID* de la imágen en *IPFS*. Además, almacena datos de auditoría como *createdAt* y *updatedAt*.

## Smart Contracts

