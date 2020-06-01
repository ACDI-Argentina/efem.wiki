# Crowdfunding Smart Contract

Permite registrar donaciones, transferencia de los fondos entre los presupuestos de las distintas entidades y el desembolso de los mismos para el financiamiento de las tareas de los proyectos.

A continuación se visualizan los componentes que conforma el smart contract.

![Crowdfunding Contract Componentes](images/design/contract/crowdfunding-components.svg)

<a name="crowdfunding-components">Figura 1</a>: **Componentes del smart contract Crowdfunding**

Como se observa, existen 5 smart contracts que constituyen la funcionalidad de crowdfunding.

- *Crowdfunding*: este es el smart contract principal, encargado de exponer servicios para registrar donaciones, trasnferir los fondos entre los presupuestos de las entidades y retirar los mismos del sistema. Mantiene como estado una lista de entidades (generalización de Dacs, Campaign y Milestone), donaciones y presupuestos.
- *DacCrowdfunding*: este smart contract permite la creación, modificación y cancelación de DACs, las cuales mantiene como lista en su estado. También provee de reglas específicas de DACs al smart contract principal *Crowdfunding*.
- *CampaignCrowdfunding*: este smart contract permite la creación, modificación y cancelación de Campaigns, las cuales mantiene como lista en su estado. También provee de reglas específicas de Campaigns al smart contract principal *Crowdfunding*.
- *MilestoneCrowdfunding*: este smart contract permite la creación, modificación y cancelación de Milestones, los cuales mantiene como lista en su estado. Permite marcar un Milestone como completado, pudiendo aprobarse o recharse por otro actor. También provee de reglas específicas de Milestones al smart contract principal *Crowdfunding*.
- *Vault*: permite registrar todos los fondos del smart contract *Crowdfunding*. Este smart contract no provee de servicios a los actores y puede ser únicamente utilizado por el smart contract principal.

En el storage del smart contract de almacenan los datos on-chain de la aplicación como se visualizan a continuación.

![Crowdfunding Contract Storage](images/design/contract/crowdfunding-storage.svg)

<a name="crowdfunding-storage">Figura 2</a>: **Datos On-Chain de la aplicación**

Las estructuras de *DAC*, *Campaign* y *Milestone* son especializaciones de *Entity*. Existe una única generación identificaciones de *Entity*, la cual es compartida por las especializaciones.

De manera off-chain se mantienen los datos de las distintas cuentas de la red RSK que participan en las entidades, vinculándolas a través de su *address*.

## Secuencias

En este apartado se describen los diagramas de secuencia más representativos del smart contract.

Los fujos y condicionales son de alto nivel y no se detallan todas las condiciones necesarias para realizar una operación. Para mayor información, referirse al [código del contrato](https://github.com/ACDI-Argentina/efem-liquidpledging).

### Creación de DAC

![Crowdfunding Contract Creación de DDACac Sequence](images/design/contract/crowdfunding-sequence-create-dac.svg)

<a name="crowdfunding-sequence-create-dac">Figura 3</a>: **Secuencia de creación de DAC**

La creación de la DAC se realiza a través del smart contract *DacCrowdfunding*, el cual primeramente delega la creación del Entity general en el smart contract principal y luego agrega la DAC a la lista con los datos suministrados por la RSK EOA y la identificación del Entity.

La creación de una Campaign y Milestone son análogos a este flujo, pero utilizando el *CampaignCrowdfunding* y el *MilestoneCrowdfunding* respectivamente.

### Donación a una DAC

![Crowdfunding Contract Donación a una DAC Sequence](images/design/contract/crowdfunding-sequence-donate-dac.svg)

<a name="crowdfunding-sequence-donate-dac">Figura 4</a>: **Secuencia de donación a una DAC**

La donación a una DAC se realiza a través del smart contract principal. Si la DAC aún acepta fondos, los mismos son transferidos al *Vault*. EL monto de la donación es sumado al presupuesto de la entidad.

Las donaciones de una Campaign y Milestone son análogos a este flujo, pero utilizando el *CampaignCrowdfunding* y el *MilestoneCrowdfunding* respectivamente para condicionar la donación.

### Transferencia de fondos

![Crowdfunding Contract Transferencia de fondos Sequence](images/design/contract/crowdfunding-sequence-transfer-funds.svg)

<a name="crowdfunding-sequence-transfer-funds">Figura 5</a>: **Secuencia de transferencia de fondos entre entidades**

La transferencia de fondos se realiza través del smart contract principal. Si las entidades especificadas aceptan dicha trasnferencia, las donaciones asociadas al presupuesto de la entidad origen son transferidas al presupuesto de la entidad destino.

Notar que *EntityCrowdfunding* puede ser *DacCrowdfunding*, *CampaignCrowdfunding* o *MilestoneCrowdfunding* según el tipo de entidad de los presupuestos especificados.

### Retiro de fondos

![Crowdfunding Contract Retiro de fondos Sequence](images/design/contract/crowdfunding-sequence-withdraw-funds.svg)

<a name="crowdfunding-sequence-withdraw-funds">Figura 6</a>: **Secuencia de retiro de fondos del sistema**

El retiro de fondos se realiza a través del smart contract principal. Para retirar los fondos, el *MilestoneCrowdfunding* debe aceptar dicho retiro para luego instruir al *Vault* para que haga la transferencia al *Recipient* del Milestone.

## Seguridad

En el siguiente diagrama se visualiza qué rol puede ejecutar cada operación. La verificación se realiza embebida en el smart contract y depende de la definición y datos de la entidad con la cual se realiza la transacción.

![Crowdfunding Contract Seguridad](images/design/contract/crowdfunding-security.svg)

<a name="crowdfunding-security">Figura 7</a>: **Seguridad de acceso a las operación del smart contract**