# Definición del producto

Plataforma de Donaciones de El Futuro está en el Monte.

La plataforma está basada en [Blockchain 4 Humanity](https://www.b4h.world), la cual partió de [Giveth Dapp](https://wiki.giveth.io/dapp).

Esta definción está basada en la [definición del producto de Giveth](https://wiki.giveth.io/dapp/product-definition).

## Resumen

El sistema consiste de las siguientes entidades principales:

- [**DACs**](#product-definition-dac) (*Decentralised Altruistic Community*). Cada DAC es una comunidad construida alrededor de una causa a la que los usuarios pueden donar. Un DAC es propiedad de un *Delegate* que puede delegar las donaciones a *Campaigns* que financian acciones que apoyan la misión del DAC.
- [**Campaigns**](#product-definition-campaign) son proyectos individuales que son propiedad de un *Campaign Manager*. Estos proyectos tienen *Milestones* a través de los cuales el proyecto puede obtener financiación.
- [**Milestones**](#product-definition-milestone) son hitos dentro de una *Campaign* y son la única forma de obtener donaciones del sistema. Los hitos propuestos deben ser aprobados por el *Campaign Manager* y deben seguir un flujo de trabajo donde varias personas puedan interactuar con él, para garantizar que se logre el hito.

Estas entidades manejan el flujo de donaciones en el sistema. Las relaciones entre ellas se representan en la [Figura 1](#product-definition-fig-relations). Cada una de estas entidades corresponde a uno o más *smart contracts*.

![Relations between DACs, Campaigns and Milestones](images/product-definition/relations.svg)

<a name="product-definition-fig-relations">Figura 1</a>: **Relación entre DACs, Campaigns y Milestones.** Los *DAC* y las *Campaigns* pueden vincularse entre sí, pero también pueden existir como entidades independientes. Se aplican reglas especiales a los *Milestones*: cada *Milestone* se puede vincular exactamente a una *Campaign*, pero pueden existir varios *Milestones* en una *Campaign*. Un *Milestone* no puede existir por sí solo sin una *Campaign* principal.

**Existen 7 roles**

- [**Campaign Manager**](#product-definition-campaign-manager): es el único propietario de una *Campaign* y puede financiar un *Milestone* con donaciones delegadas a la *Campaign*.
- [**Campaign Reviewer**](#product-definition-campaign-reviewer): puede cancelar *Campaigns* y supervisar la finalización de cualquier *Milestone* dentro de la *Campaign*.
- [**Delegate**](#product-definition-delegate): es el único propietario de un *DAC* y puede delegar dinero del *DAC* en una *Campaign* o un *Milestone* dentro de la *Campaign*.
- [**Giver**](#product-definition-giver): donante de dondos (Ether) a un *DAC*, *Campaign* o *Milestone*.
- [**Milestone Manager**](#product-definition-milestone-manager): es responsable de asegurarse de que se logre un *Milestone*.
- [**Milestone Reviewer**](#product-definition-milestone-reviewer): revisa la finalización de un *Milestone* (opcional).
- [**Recipient**](#product-definition-recipient): recibe donaciones al completarse un *Milestone*.

El alcance en el cual actúa cada rol puede verse en la [Figura 2](#product-definition-fig-role-locality).

![Relations between DACs, Campaigns and Milestones](images/product-definition/role-locality.svg)

<a name="product-definition-fig-role-locality">Figura 2</a>: **Alcance de roles.** Todos los roles tienen un alcance limitado. Cada *DAC* contiene exactamente un *Delegate*, cada *Campaign* tiene un *Campaign Manager* y un *Campaign Reviewer* y cada *Milestone* tiene un *Milestone Manager*, un *Milestone Reviewer* y un *Recipient*. El *Giver* no está explícitamente asociado con ninguna entidad, pero puede interactuar con todas ellas.

Cada entidad dentro del sistema está representada por una *RSK Address*. Por ahora, estas son cuentas simples creadas al registrarse; eventualmente, estos roles podrían ser cubiertos por un multisig, oráculo, DAO, etc.

## Detalle

Se describirá cómo es el flujo de donaciones a través de las entidades y qué acciones puede tomar cada uno de los roles en el sistema.

### <a name="product-definition-giver">Giver</a>

El término *Giver* describe a cualquier usuario de la plataforma que realiza una donación a una *DAC*, *Campaign* o *Milestone*. En la [Figura 3](#product-definition-fig-money-flow) se pueden ver todos los flujos de donaciones del usuario. Los *Giver* pueden interactuar con las 3 entidades, pero no son explícitamente parte de ninguna, a menos que elijan unirse a una *DAC* o asumir también otro rol. Los casos de uso del usuario pueden verse en la [Figura 4](#product-definition-fig-giver-usecase).

![Money Flow](images/product-definition/money-flow.svg)

<a name="product-definition-fig-money-flow">Figura 3</a>: **Flujo de donaciones.** Un *Giver* puede dar *R-BTC* a un *DAC*, una *Campaign* o directamente a un *Milestone*. Desde un *DAC*, el dinero puede delegarse en una *Campaign* y desde allí, las donaciones pueden bloquearse en un *Milestone* dentro de la *Campaign* a la que se donaron los fondos. La única forma en que un *Recipient* puede retirar fondos del sistema es completando con éxito un *Miestone*.

![Giver Use Case Diagram](images/product-definition/giver-usecase.svg)

<a name="product-definition-fig-giver-usecase">Figura 4</a>: **Diagrama de casos de uso**. Presenta todas las posibles acciones de un [Giver](#product-definition-giver).

### <a name="product-definition-dac">DAC</a>

La DAC (Decentralised Altruistic Communities), es la entidad más general en el sistema. El propósito de un *DAC* es unir a los donantes en torno a una causa y brindarles la posibilidad de dar dinero a una causa sin tener que investigar las *Campaign* exactas, destinadas a hacer un cambio. El *Giver* puede recuperar cualquier dinero donado a un *DAC*, sin embargo, desaconsejamos encarecidamente a los que lo hagan. Los fondos permanecen en el *DAC* hasta que el *Giver* los recupere o que un *Delegate* los delegue a en una *Campaign* o a un *Milestone*.

#### <a name="product-definition-delegate">Delegate</a>

Un *Delegate* es un usuario registrado que posee un *DAC*. Pueden delegar los fondos donados a sus *DAC*. El diagrama de caso de uso en la [Figura 5](#product-definition-fig-delegate-usecase) muestra todas las acciones posibles que un *Delegate* puede tomar. Las donaciones no se pueden dividir, por lo tanto, cualquier donación debe delegarse por completo con el monto total en una *Campaign* o *Milestone*. Una delegación es un proceso en el que la donación hecha a un *DAC* se transfiere a una *Campaign* o *Milestone*. Una vez delegado, el *Giver* tiene 3 días para rechazar la delegación. Después de ese tiempo, el dinero queda bloqueado en la *Campaign* o *Milestone* en el que se delegó el dinero. Este proceso se visualiza en [Figura 6](#product-definition-fig-dac-campaign-donation-stateiagram) para delegar en una *Campaign* y en [Figura 7](#product-definition-fig-dac-milestone-donation-statediagram) para delegar directamente en un *Milestone*.

![Delegate Use Case Diagram](images/product-definition/delegate-usecase.svg)

<a name="product-definition-fig-delegate-usecase">Figura 5</a>: **Diagrama de casos de uso** con todas las acciones posible de un [Delegate](#product-definition-delegate).

![DAC to Campaign delegation state diagram](images/product-definition/dac-campaign-donation-statediagram.svg)

<a name="product-definition-fig-dac-campaign-donation-statediagram">Figura 6</a>: **Diagrama de estados de delgación DAC -> Campaign**, presenta cómo una donación hecha a una DAC es delegada a una Campaign.

![DAC to Milestone delegation state diagram](images/product-definition/dac-milestone-donation-statediagram.svg)

<a name="product-definition-fig-dac-milestone-donation-statediagram">Figura 7</a>: **Diagrama de estados de delgación DAC -> Milestone**, presenta cómo una donación hecha a una DAC es delegada directamente a un Milestone.

### <a name="product-definition-campaign">Campaign</a>

Una *Campaign* representa uno o más proyectos individuales. Las donaciones hechas a una *Campaign* están bloqueadas y, a menos que la *Campaign* se cancele, el *Giver* ya no tiene control sobre la donación. La razón por la cual se bloquean las donaciones es para darles a las personas detrás de la *Campaign* cierto nivel de certeza de que pueden contar con recibir las donaciones y comprometerlas con uno de sus *Milestones*. La [Figura 6](#product-definition-fig-dac-campaign-donation-stateiagram) mencionada anteriormente describe el flujo de donación de un *DAC* a una *Campaign* y la [Figura 10](#product-definition-fig-campaign-donation-statediagram) muestra el diagrama de estado para donaciones directas a una *Campaign*.

#### <a name="product-definition-campaign-manager">Campaign Manager</a>

Un *Campaign Manager* es un usuario registrado que ha creado una *Campaign* (y por lo tanto adquiere la propiedad exclusiva de la misma). La función del *Campaign Manager* es crear *Milestones* a través de los cuales puedan financiar el trabajo de las personas y el costo de los recursos detrás del proyecto. La [Figura 8](#product-definition-fig-campaign-manager-manager-usecase) describe todas las acciones que puede realizar un *Campaign Manager*.

![Campaign Manager Usecase Diagram](images/product-definition/campaign-manager-usecase.svg)

<a name="product-definition-fig-campaign-manager-usecase">Figura 8</a>: **Diagrama de casos de uso** con todas las posibles acciones que un [Campaign Manager](#product-definition-campaign-manager) puede realizar.

#### <a name="product-definition-campaign-reviewer">Campaign Reviewer</a>

Debido a que las donaciones a una *Campaign* están bloqueadas, se agrega un rol de *Campaign Reviewer* para supervisar el progreso de la misma. Un *Campaign Reviewer* es un usuario registrado que tiene el poder de rechazar la finalización de un *Milestone* (establecer un objetivo no cumplido), cancelar *Milestones* (duplicados, prevenir el fraude) e incluso cancelar una *Campaign* si es necesario (para evitar el fraude). Se pueden ver todas las acciones posibles de los *Campaign Reviewer* en [Figura 9](#product-definition-fig-campaign-reviewer-usecase).

![Campaign Reviewer Usecase Diagram](images/product-definition/campaign-reviewer-usecase.svg)

<a name="product-definition-fig-campaign-reviewer-usecase">Figura 9</a>: **Diagrama de casos de uso** con todas las posibles acciones que un [Campaign Reviewer](#product-definition-campaign-reviewer) puede realizar.

![Campaign Donation state diagram](images/product-definition/campaign-donation-statediagram.svg)

<a name="product-definition-fig-campaign-donation-statediagram">Figura 10</a>: **Diagrama de estados de donaciones a Campaign.**

### <a name="product-definition-milestone">Milestone</a>

Los *Milestones* se pueden crear dentro de una *Campaign* y son la única forma de obtener donaciones del sistema. Los *Giver* pueden donar dinero directamente a un *Milestone*: el flujo de donación se muestra en la [Figura 14](#product-definition-fig-milestone-donation-stateiagram).

Los *Milestones* requieren un flujo de trabajo específico, donde varios roles tienen que trabajar con el hito para que se complete y para que los fondos donados transfieran la propiedad al *Recipient* y permitan que las donaciones se retiren del sistema (ver [Figura 15](#product-definition-fig-milestone-showniagram)). Cada *milestone* tiene una fecha de finalización, en la que debe completarse o se cancelará.

Información requerida para crear un *Milestone*:
  - Cantidad requerida de *Ether* **(R-BTC!)**
  - Descripción de las condiciones por las cuales se considera completo.

#### <a name="product-definition-milestone-manager">Milestone Manager</a>

Un *Milestone Manager* es un usuario registrado que ha sido nominado por el *Campaign Manager*. La función del *Milestone Manager* es asegurarse de que se haya logrado el trabajo y el estado objetico del *Milestone*. Una vez que se ha alcanzado un estado de finalización, el *Milestone Manager* necesita marcar el *Milestone* como completado. Si hubiera algún problema importante, tiene el poder de cancelar el *Milestone*.

![Milestone Manager Use-case Diagram](images/product-definition/milestone-manager-usecase.svg)

<a name="product-definition-fig-campaign-manager-usecase">Figura 11</a>: **Diagrama de casos de uso** con todas las posibles acciones de un [Milestone Manager](#product-definition-milestone-manager).

#### <a name="product-definition-milestone-reviewer">Milestone Reviewer</a>

Debido a que las donaciones directas de los *Giver* a un *Milestone* se bloquean de inmediato, cada *Milestone* requiere un rol de *Milestone Reviewer* para supervisar el progreso del mismo. Un *Milestone Reviewer* es un usuario registrado que es designado por el *Campaign Manager* al crear un *Milestone*. Tienen el poder de aprobar la finalización exitosa, rechazar la finalización exitosa o incluso cancelar el *Milestone* en caso de sospecha de fraude. Se pueden ver todas las acciones posibles para los *Milestone Reviewers* en la [Figura 12](#product-definition-fig-campaign-reviewer-usecase).

![Milestone Reviewer Usecase Diagram](images/product-definition/milestone-reviewer-usecase.svg)

<a name="product-definition-fig-campaign-reviewer-usecase">Figura 12</a>: **Diagrama de casos de uso** con todas las acciones posibles de un [Milestone Reviewer](#product-definition-milestone-reviewer).

#### <a name="product-definition-recipient">Recipient</a>

Un *Recipient* es un usuario registrado, que recibirá el pago de su *Milestone* completado con éxito. En la mayoría de los casos, el *Recipient* sería el *Milestone Manager*, ya que son los que trabajan en el *Milestone*. Sin embargo, puede haber algunos casos en los que se recompense a otra persona (por ejemplo, pagos directos para liquidar la factura de un proveedor).

![Recipient Usecase Diagram](images/product-definition/recipient-usecase.svg)

<a name="product-definition-fig-recipient-usecase">Figura 13</a>: **Diagrama de casos de uso** con todas las posibles acciones de un [Recipient](#product-definition-milestone-recipient)

![Milestone Donation State Diagram](images/product-definition/milestone-donation-statediagram.svg)

<a name="product-definition-fig-milestone-statediagram">Figura 14</a>: **Diagrama de estados de donaciones a un Milestone.**

![Milestone State Diagram](images/product-definition/milestone-statediagram.svg)

<a name="product-definition-fig-milestone-statediagram">Figura 15</a>: **Diagrama de estados completo de Milestone.** Además de estados y acciones, este diagrama también muestra quién es el actor que puede tomar estas acciones.

### <a name="product-definition-time">Time</a>

Muchas acciones dentro del sistema son automáticas, ejecutadas en cierto tiempo.

La primer acción **aprobación de delegación**, la cual es automáticamente ejecutada después de 3 días que el usuario no rechaza la delegación 

Además, cada *Milestone* tiene un **tiempo límite** dentro del cual debe ser cumplimentado. Si se alcanza este tiempo sin llegar al estado `Authorisation for Payment`, el *Milestone* es cancelado automáticamente.

Otra tarea automática es **liberar pago de Milestone una vez que es marcado como completado**. Por defecto, como medida de seguridad, las donaciones para *Milestones* completados con éxito tienen un período de 3 días después del cual se pueden recuperar los fondos.

Por último si un **Milestone es marcado como completado y el Reviewer no realiza ninguna acción**, el mismo es automáticamente aprobado para ser completado y alcanza el estado `Authorised for Payment`.

![Automatic Actions Usecase Diagram](images/product-definition/time-usecase.svg)

<a name="product-definition-fig-recipient-usecase">Figura 16</a>: **Diagrama de casos de uso** se listan todas las [acciones automáticas](#product-definition-time).