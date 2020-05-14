# Definición de producto

Plataforma de Donaciones de El Futuro está en el Monte.

La plataforma está basada en [Blockchain 4 Humanity](https://www.b4h.world), la cual partió de [Giveth Dapp](https://wiki.giveth.io/dapp).

## Resumen

El sistema consiste de:

- [**DACs**](#product-definition-dac) (*Decentralised Altruistic Community*). Cada DAC es una comunidad construida alrededor de una causa a la que los usuarios pueden donar. Un DAC es propiedad de un *Delegate* que puede delegar las donaciones a *Campaigns* que financian acciones que apoyan la misión del DAC.
- [**Campaigns**](#product-definition-campaign) son proyectos individuales que son propiedad de un *Campaign Manager*. Estos proyectos tienen *Milestones* a través de los cuales el proyecto puede obtener financiación.
- [**Milestones**](#product-definition-milestone) son hitos dentro de una *Campaign* y son la única forma de obtener donaciones del sistema. Los hitos propuestos deben ser aprobados por el *Campaign Manager* y deben seguir un flujo de trabajo donde varias personas puedan interactuar con él, para garantizar que se logre el hito.

**Existen 7 roles:**

- [**Campaign Manager**](#product-definition-campaign-manager): es el único propietario de una *Campaign* y puede financiar un *Milestone* con donaciones delegadas a la *Campaign*.
- [**Campaign Reviewer**](#product-definition-campaign-reviewer): puede cancelar *Campaigns* y supervisar la finalización de cualquier *Milestone* dentro de la *Campaign*.
- [**Delegate**](#product-definition-delegate): es el único propietario de un *DAC* y puede delegar dinero del *DAC* en una *Campaign* o un *Milestone* dentro de la *Campaign*.
- [**Giver**](#product-definition-giver): donante de dondos (Ether) a un *DAC*, *Campaign* o *Milestone*.
- [**Milestone Manager**](#product-definition-milestone-manager): es responsable de asegurarse de que se logre un *Milestone*.
- [**Milestone Reviewer**](#product-definition-milestone-reviewer): revisa la finalización de un *Milestone* (opcional).
- [**Recipient**](#product-definition-recipient): recibe donaciones al completarse un *Milestone*.

Cada entidad dentro del sistema está representada por una *RSK Address*. Por ahora, estas son cuentas simples creadas al registrarse; eventualmente, estos roles podrían ser cubiertos por un multisig, oráculo, DAO, etc.

## Detalle

Hay 3 entidades distintas en el sistema que manejan el flujo de donaciones. Las relaciones entre ellas se representan en la [Figura 1](#product-definition-fig-relations). Cada una de estas entidades corresponde a uno o más *smart contracts*.

![Relations between DACs, Campaigns and Milestones](images/product-definition/relations.svg)

<a name="product-definition-fig-relations">Figura 1</a>: **Relación entre DACs, Campaigns y Milestones.** Los *DAC* y las *Campaigns* pueden vincularse entre sí, pero también pueden existir como entidades independientes. Se aplican reglas especiales a los *Milestones*: cada *Milestone* se puede vincular exactamente a una *Campaign*, pero pueden existir varios *Milestones* en una *Campaign*. Un *Milestone* no puede existir por sí solo sin una *Campaign* principal.

### <a name="product-definition-giver">Giver</a>

El término *Giver* describe a cualquier usuario de la plataforma que realiza una donación a una *DAC*, *Campaign* o *Milestone*. En la [Figura 2](#product-definition-fig-money-flow) se pueden ver todos los flujos de donaciones del usuario. Los *Giver* pueden interactuar con las 3 entidades, pero no son explícitamente parte de ninguna, a menos que elijan unirse a un *DAC* o asumir también otro rol. El alcance en el cual actúa cada rol puede verse en la [Figura 3](#product-definition-fig-role-locality). Los casos de uso del usuario pueden verse en la [Figura 4](#product-definition-fig-giver-usecase).

![Money Flow](images/product-definition/money-flow.svg)

<a name="product-definition-fig-money-flow">Figura 2</a>: **Flujo de donaciones.** Un *Giver* puede dar *R-BTC* a un *DAC*, una *Campaign* o directamente a un *Milestone*. Desde un *DAC*, el dinero puede delegarse en una *Campaign* y desde allí, las donaciones pueden bloquearse en un *Milestone* dentro de la *Campaign* a la que se donaron los fondos. La única forma en que un *Recipient* puede retirar fondos del sistema es completando con éxito un *Miestone*.


![Relations between DACs, Campaigns and Milestones](images/product-definition/role-locality.svg)

<a name="product-definition-fig-role-locality">Figure 3</a>: **Alcance de roles.** Todos los roles tienen un alcance limitado. Cada *DAC* contiene exactamente un *Delegate*, cada *Campaign* tiene un *Campaign Manager* y un *Campaign Reviewer* y cada *Milestone* tiene un *Milestone Manager*, un *Milestone Reviewer* y un *Recipient*. El *Giver* no está explícitamente asociado con ninguna entidad, pero puede interactuar con todas ellas.

![Giver Use Case Diagram](images/product-definition/giver-usecase.svg)

<a name="product-definition-fig-giver-usecase">Figura 4</a>: **Diagrama de casos de uso**. Presenta todas las posibles acciones de un [Giver](#product-definition-giver).

### <a name="product-definition-dac">DAC</a>

DACs (Decentralised Altruistic Communities), are the most general entity in the Giveth System. The purpose of a DAC is to unite Givers around a cause and provide them with the possibility to give money to a cause without having to research the exact Campaigns, destined to make a change. Any money donated to a DAC can be retrieved by the Giver, however we strongly discourage Givers to do so. The funds remain in the DAC until they are taken back by the Giver, or delegated to either a Campaign or a Milestone.

#### <a name="product-definition-delegate">Delegate</a>

A Delegate is a registered user owning a DAC. They can delegate the funds donated to their DACs. The 'use case diagram' in [Figure 5](#product-definition-fig-delegate-usecase) shows all possible actions a Delegate can take. Currently, in the MVP version of Giveth, donations can not be split, hence any donation needs to be fully delegated with the total amount to a Campaign or a Milestone. A delegation is a process, where the donation pledged to a DAC is transferred to a Campaign or Milestone. Once delegated, the Giver has 3 days to reject the delegation. After that time, the money is locked in the Campaign or Milestone to which the money was delegated. This process is visualised in [Figure 6](#product-definition-fig-dac-campaign-donation-statediagram) for delegating to a Campaign and in [Figure 7](#product-definition-fig-dac-milestone-donation-statediagram) for delegating directly to a Milestone.

![Delegate Use Case Diagram](../images/product-definition/delegate-usecase.svg)

<a name="product-definition-fig-delegate-usecase">Figure 5</a>: **Use case diagram** with all the actions the [Delegate](#product-definition-delegate) can take.

![DAC to Campaign delegation state diagram](../images/product-definition/dac-campaign-donation-statediagram.svg)

<a name="product-definition-fig-dac-campaign-donation-statediagram">Figure 6</a>: **State diagram for DAC -> Campaign delegation flow**, showing how donations made to a DAC are delegated to a Campaign.

![DAC to Milestone delegation state diagram](../images/product-definition/dac-milestone-donation-statediagram.svg)

<a name="product-definition-fig-dac-milestone-donation-statediagram">Figure 7</a>: **State diagram for DAC -> Milestone delegation flow**, showing how donations made to a DAC are delegated directly to a Milestone.

### <a name="product-definition-campaign">Campaign</a>

In the Giveth System, a Campaign represents one or more individual project(s) which take action to make a change in the world. Donations made to a Campaign are locked and unless the Campaign gets cancelled, the Giver no longer has control over the donation. The reason why we lock the donations, is to give the people behind the Campaign some level of certainty that they can count on getting the pledged donations and pledge them to one of their Milestones. The previously mentioned [Figure 6](#product-definition-fig-dac-campaign-donation-statediagram) describes the donation flow from a DAC to a Campaign and [Figure 10](#product-definition-fig-campaign-donation-statediagram) shows the state diagram for direct donations to a Milestone.

#### <a name="product-definition-campaign-manager">Campaign Manager</a>

A Campaign Manager is a registered user who has created a Campaign (and therefore acquires sole ownership of the new Campaign). The role of the Campaign manager is to create Milestones through which they can fund the work of people and cost of resources behind the project. [Figure 8](#product-definition-fig-campaign-manager-usecase) depicts all the actions a Campaign manager can take.

![Campaign Manager Usecase Diagram](../images/product-definition/campaign-manager-usecase.svg)

<a name="product-definition-fig-campaign-manager-usecase">Figure 8</a>: **Use case diagram** with all possible actions the [Campaign Manager](#product-definition-campaign-manager) can take.

#### <a name="product-definition-campaign-reviewer">Campaign Reviewer</a>
Because donations to a Campaign are locked, we have added a Campaign Reviewer role to give some oversight over the Campaign's progress. A Campaign Reviewer is a registered user who has the power to reject a Milestone's completion (set goal unfulfilled), cancel Milestones (duplicates, prevent fraud) and even cancel a Campaign if necessary (to prevent fraud). You can see all possible actions for Campaign Reviewers in [Figure 9](#product-definition-fig-campaign-reviewer-usecase).

![Campaign Reviewer Usecase Diagram](../images/product-definition/campaign-reviewer-usecase.svg)

<a name="product-definition-fig-campaign-reviewer-usecase">Figure 9</a>: **Use case diagram** with all possible actions a [Campaign Reviewer](#product-definition-campaign-reviewer) can take.

![Campaign Donation state diagram](../images/product-definition/campaign-donation-statediagram.svg)

<a name="product-definition-fig-campaign-donation-statediagram">Figure 10</a>: **State diagram for donations made to Campaign.**

### <a name="product-definition-milestone">Milestone</a>

Milestones can be created within a Campaign and are the only way to get donations out of the Giveth system. Givers can donate money directly to a Milestone: The actual donation flow is very simple and is depicted in [Figure 14](#product-definition-fig-milestone-donation-statediagram).

Milestones require a specific workflow, where several roles have to work with the Milestone in order for it to be completed and for the donated funds to transfer ownership to the Receiver and allow the donations to be taken out of the Giveth system (see [Figure 15](#product-definition-fig-milestone-statediagram)). Each Milestone has a completion date, by which it needs to be completed or it will be cancelled.

Required information upon creation of a Milestone are:
  - requested amount of Ether
  - description of conditions to be fulfilled to complete the Milestone.

#### <a name="product-definition-milestone-manager">Milestone Manager</a>

A Milestone Manager is a registered user who has been nominated by the Campaign Manager. The role of the Milestone Manager is to make sure the work and the status described in the Milestone has been achieved. Once a state of completion has been achieved, the Milestone Manager needs to mark the Milestone complete. Should there be any major issues, they have the power to cancel the Milestone.

![Milestone Manager Use-case Diagram](../images/product-definition/milestone-manager-usecase.svg)

<a name="product-definition-fig-campaign-manager-usecase">Figure 11</a>: **Use case diagram** with all possible actions a [Milestone Manager](#product-definition-milestone-manager) can take.

#### <a name="product-definition-milestone-reviewer">Milestone Reviewer</a>

Because direct donations by Givers to a Milestone are locked immediately, each Milestone requires a Milestone Reviewer role to keep an oversight on the Milestone progress. A Milestone Reviewer is a registered user who is appointed by the Campaign Manager upon creation of a Milestone. They have the power to approve successful completion, reject successful completion or even cancel the Milestone in case of suspected fraud. You can see all possible actions for Milestone Reviewers in [Figure 12](#product-definition-fig-campaign-reviewer-usecase).

![Milestone Reviewer Usecase Diagram](../images/product-definition/milestone-reviewer-usecase.svg)

<a name="product-definition-fig-campaign-reviewer-usecase">Figure 12</a>: **Use case diagram** with all possible actions a [Milestone Reviewer](#product-definition-milestone-reviewer) can take.

#### <a name="product-definition-recipient">Recipient</a>

A Recipient is a registered user, who will receive payment from their successfully completed Milestone. In the majority of cases, the Recipient would be the Milestone Manager as they are the ones working on the Milestone. However, there may be some cases where someone else is being rewarded (for example direct payments to settle a suppliers bill).

![Recipient Usecase Diagram](../images/product-definition/recipient-usecase.svg)

<a name="product-definition-fig-recipient-usecase">Figure 13</a>: **Use case diagram** with all possible actions a [Recipient](#product-definition-milestone-recipient) can take.

![Milestone Donation State Diagram](../images/product-definition/milestone-donation-statediagram.svg)

<a name="product-definition-fig-milestone-statediagram">Figure 14</a>: **State diagram for donations made to a Milestone.**

![Milestone State Diagram](../images/product-definition/milestone-statediagram.svg)

<a name="product-definition-fig-milestone-statediagram">Figure 15</a>: **Full Milestone workflow state diagram.** Apart from states and actions, this diagram also shows who is the actor that can take these actions.

### <a name="product-definition-time">Time</a>

Many actions within the Giveth MVP System are automatic actions that are executed with time delay.

The first action is **delegation approval** which is automatically invoked after 3 days if the user does not reject the delegation before time-out.

Additionally, each Milestone has some **timespan for fulfillment**. Should this date be reached without achieving the `Authorisation for Payment` state, the Milestone gets cancelled automatically.

Another automated action is **releasing Milestone payout once it was marked as complete**. By default, as a security measure, donations for successfully completed Milestones have a 3 days period after which the funds can be retrieved.

Lastly, if a **Milestone is marked as complete and the Reviewers don't take any action**, the Milestone is automatically approved to be complete and achieves the state `Authorised for Payment`.

![Automatic Actions Usecase Diagram](../images/product-definition/time-usecase.svg)

<a name="product-definition-fig-recipient-usecase">Figure 16</a>: **Use case diagram** listing all [Automatic Actions](#product-definition-time).