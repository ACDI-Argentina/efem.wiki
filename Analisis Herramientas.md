# Análisis de herramientas

Aquí se encuentran los principales enlaces para iniciar la capacitación en las tecnologías y herramientas del proyecto.

## RSK

[RSK](https://www.rsk.co) es la Blockchain sobre la cual se monta la plataforma de crowdunding de *El Futuro está en el Monte*.

La información para desarrolladores se encuentra [aquí](https://developers.rsk.co/).

## Giveth

[Giveth Dapp](https://wiki.giveth.io/dapp) es la plataforma de crowdfunding base que se analizó para iniciar el proyecto de crowdunding de *El Futuro está en el Monte*.

Dicha herramienta funciona sobre Ethereum Mainnet, vinculada a la blockchain Rinkeby testnet a través de un [bridge](https://github.com/Giveth/giveth-bridge) por problemas de escalabilidad. El artículo [Tackling Ethereum scalability issues](https://medium.com/giveth/tackling-ethereum-scalability-issues-29bd700b5060) escrito por Vojtěch Šimetka describe dicho problema.

Giveth cuenta con [configuración para funcionar sobre RSK](https://github.com/Giveth/feathers-giveth#rsk) pero según se inspeccionó en el código de los [repositorios](https://github.com/Giveth), es un trabajo incompleto y que aún requeriría de un bridge, el cual está altamente acoplado a la aplicación.

Cabe mencionar que la documentación del bridge dice los siguiente: *Currently these contracts are a temporary solution until, a more robust bridging system is ready. Both contracts are pausable which will allow use to migrate to a new bridge at a future date.*.

El trabajo sobre RSK se bifurcó en el proyecto [Blockchain 4 Humanity](https://github.com/blockchain4humanity) a partir de Giveth, con la finalidad de que la Dapp funcione de manera nativa con RSK. Este trabajo fue iniciado por *Vojtěch Šimetka* y *RJ Ewing*. Esto fue discutido en la [Giveth Governance Meeting #43](https://wiki.giveth.io/dac/meeting-notes/gov-meeting-43) del 20 de septiembre de 2018, en la cual Vojtěch Šimetka se separa del equipo de Giveth. La alternativa de RSK como solución a los problemas de performace de había discutido previamente en la [Giveth Governance Meeting #21](https://wiki.giveth.io/dac/meeting-notes/gov-meeting-21).

Como uno de los principales requerimientos de El Futuro está en el Monte es que la plataforma de crowdfunding funcione sobre RSK, se opta por el fork de *Blockchain 4 Humanity* como base de la plataforma, a pesar de contar actualmente con una comunidad más reducida que la original de Giveth.

## Blockchain 4 Humanity

[Blockchain 4 Humanity](https://github.com/blockchain4humanity) es un fork de Giveth, que a diferencia de su origen, ofrece una integración nativa con RSK.