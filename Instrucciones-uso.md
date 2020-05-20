# Instrucciones de uso

En este apartado se describen las acciones que debe hacer un usuario para utilizar la aplicación.

Las instrucciones e ilustraciones hacen referencia a un ambiente de desarrollo o de testing y las instrucciones no están orientas a un usuario final, sino a un técnico (desarrollador, tester).

*El manual de usuario final aún no se ha construido ya que requiere de una estrategia de comunicación simple.*

## Ingreso y registración

- Ingresar a la aplicación especificando la URL http://localhost:3010.

Dependiendo si el usuario ya cuenta con una wallet en el browser, se iniciará alguno de los siguiente mecanismos de ingreso.

**Si el usuario no cuenta con una wallet instalada**

Se solicitará la creación de una wallet a través de [Portis](https://www.portis.io). Si el usuario ya cuenta con una wallet de Portis, entonces se solicitará autenticación en la misma.

![Portis Show](images/manual/portis-show.png)

![Portis Login](images/manual/portis-login.png)

Esta wallet se iniciará con la especificación de la blockchain que provee la dapp.

La wallet puede ser abierta ingresando a [https://wallet.portis.io](https://wallet.portis.io).

**Si el usuario ya cuenta con una wallet instada**

Si el usuario ya tiene una wallet instalada, por ejemplo [MetaMask](https://metamask.io), 
el usuario debe autenticarse y configurar la red adecuada para usar la dapp.

Por ejemplo, para configurar la red *RSK Regtest*:

![MetaMask RSK Regtest](images/manual/metamask-rsk-regtest.png)

Una vez autenticado, el usuario debe autorizar a la dapp a utilizar dicha wallet.

![MetaMask App Authorization](images/manual/metamask-app-authorization.png)

El usuario debe presionar el botón *Register* para iniciar la registración. La registración requiere que el usuario firme un mensaje para probar que es dueño de la cuenta. Ver [MetaMask Signature Request](https://metamask.zendesk.com/hc/en-us/articles/360015488751-Signature-Request-Warnings-eth-sign).

Completar el perfil especificando nombre, email, foto y link de una red social.

## Crear una DAC

Para crear una DAC, el usuario debe estar registrado y su *address* de la wallet debe encontrarse en la lista blanca de [Delegates](Definicion-producto#product-definition-delegate) (*efem-dapp-feathers/config/default.json -> delegateWhitelist*).

El usuario debe presionar el botón *Create a Fund*.

Completar el nombre, explicación, foto y enlace donde se encuentra la comunidad.

## Donar a una DAC