# Liquid Pledging

Permite la distribución de los fondos, conservando la propiedad de los mismos sobre los donantes originales.

A partir de los *Admins (Giver, Delegate, Project)* se crean los compromisos de pagos, denominados *Pledges*. Los *Pledges* pueden ser tranferidos entre los distintos *Admins* registrados.
Los fondos entrantes (donaciones) al sistema se almacenan en el contrato *Vault*, el cual lleva registro de todos los pagos y sus estados. Los pagos son registrados como un lista de *Payment*. La salida de los fondos es descontada del *Vault*.

A continuación se visualizan las entidades más importantes del contrato:

![Liquid Pledging - Entities](images/giveth/liquid-pledging-entities.svg)

El siguiente diagrama presenta todos los componentes del contrato que implementan el comportamiento del mismo.

![Liquid Pledging - Components](images/giveth/liquid-pledging-components.svg)

El código del contrato puede obtenerse desde [aquí](https://github.com/Giveth/liquidpledging).

El smart contract no separa datos de lógica negocio, por lo que la actualización es un problema.

## Plugins

Las transferencias de pledges del smart contract LiquidPledging pueden ser customizadas según el admin a partir de plugins que implementen la interface *ILiquidPledgingPlugin*.

### Campaign Plugin

![Liquid Pledging - Campaign Plugin](images/giveth/liquid-pledging-campaign-plugin.svg)

El plugin puede obtenerse desde [aquí](https://github.com/Giveth/lpp-campaign).

### Milestone Plugin

![Liquid Pledging - Milestone Plugin](images/giveth/liquid-pledging-milestone-plugin.svg)

El plugin puede obtenerse desde [aquí](https://github.com/Giveth/lpp-capped-milestone).