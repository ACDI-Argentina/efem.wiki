# Análisis

En este apartado se describen las funcionalidades de la plataforma de Crowdfunding según los casos de usos de cada actor mencionados en la [definción del producto](Definicion-producto).

## <a name="analisis-giver">Giver</a>

Análisis a partir de los [casos de uso](Definicion-producto#product-definition-giver) de un *Giver*.

### Crear wallet

Existen dos configuraciones del browser desde donde el usuario puede acceder a la dapp:
- Sin una wallet instalada.
- Con una wallet instalada.

Cuando el usuario ingresa a un browser que no cuenta con una wallet instalada, la dapp por defecto requiere que el usuario se autentique a través de la wallet [Portis](https://www.portis.io). Portir forma parte de la aplicación y se configura para interactuar con un nodo de la blockchain preconfigurado.

En el caso que el usuario ingrese desde un browser con una wallet intalada previamente, por ejemplo [MetaMask](https://metamask.io), éste deberá configurar la red de la wallet con la cual desea iteractuar.

### Registrarse

El usuario se registra en el sistema a través de su wallet, firmando un mensaje. Opcionalmente, el usuario puede completar su perfil proporcionado su nombre, mail, foto y un link de una red social.

