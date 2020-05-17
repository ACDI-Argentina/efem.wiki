# Evaluación de herramientas

En esta sección se describen las principales herramientas que han sido evaluadas en el proyecto.

## Giveth

[Giveth Dapp](https://wiki.giveth.io/dapp) es la plataforma de donaciones base que se analizó para iniciar el módulo de crowdunding de *El Futuro está en el Monte*.

La herramienta funciona sobre Ethereum Mainnet, vinculada a la blockchain Rinkeby Testnet a través de un [bridge](https://github.com/Giveth/giveth-bridge) por problemas de escalabilidad. El artículo [Tackling Ethereum scalability issues](https://medium.com/giveth/tackling-ethereum-scalability-issues-29bd700b5060) escrito por Vojtěch Šimetka describe dicho problema.

Giveth cuenta con [configuración para funcionar sobre RSK](https://github.com/Giveth/feathers-giveth#rsk) pero según se inspeccionó en el código de los [repositorios](https://github.com/Giveth), es un trabajo incompleto y que aún requeriría de un bridge, el cual está altamente acoplado a la aplicación. Cabe mencionar que la documentación del bridge describe lo siguiente: *Currently these contracts are a temporary solution until, a more robust bridging system is ready. Both contracts are pausable which will allow use to migrate to a new bridge at a future date.*

El trabajo iniciado sobre RSK se bifurcó en el proyecto [Blockchain 4 Humanity](https://www.b4h.world) a partir de Giveth, con la finalidad de que la dapp funcione de manera nativa con RSK sin requerir de un bridge. Este trabajo fue iniciado por *Vojtěch Šimetka* y *RJ Ewing*. Esto fue discutido en la [Giveth Governance Meeting #43](https://wiki.giveth.io/dac/meeting-notes/gov-meeting-43) del 20 de septiembre de 2018 en la cual Vojtěch Šimetka se separa del equipo de Giveth. La alternativa de RSK como solución a los problemas de performace se había discutido previamente en la [Giveth Governance Meeting #21](https://wiki.giveth.io/dac/meeting-notes/gov-meeting-21) el 1 de febrero de 2018.

*Conlusión*

Como uno de los principales RNF de El Futuro está en el Monte es que la plataforma de crowdfunding funcione sobre RSK, se opta por el fork de *Blockchain 4 Humanity* como base de la plataforma, a pesar de contar actualmente con una comunidad más reducida que la original de Giveth. Además, dicha solución no requiere contar con una blockchain de testing.

## Blockchain 4 Humanity (b4H)

[Blockchain 4 Humanity](https://www.b4h.world) es un fork de Giveth, que a diferencia de su origen, ofrece una integración nativa con RSK.

El proyecto es open source y está en [Github](https://github.com/blockchain4humanity).

### b4H vs Giveth

**Giveth**

- Ventajas
    - Mayor comunidad (38 contributors)
    - Mator mantenimiento en el producto base

- Desventajas
    - Requiere de un bridge a una blockchain de testing
    - No está completamente integrada a RSK

**b4H**

- Ventajas
    - Está integrada de manera nativa a RSK
    - No requiere de un brigde a un blockchain de testing

- Desventajas
    - Menor comunidad (2 contributor principales)
    - Menor mantenimiento.
