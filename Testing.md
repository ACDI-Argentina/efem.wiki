# Testing

En este apartado se describen las pruebas realizadas sobre la plataforma de Crowdfunding según los casos de usos de cada actor mencionados en la [definción del producto](Definicion-producto).

## <a name="testing-giver">Giver</a>

Pruebas sobre los [casos de uso](Definicion-producto#product-definition-fig-giver-usecase) de un *Giver*.

- **Crear wallet**: Funciona
- **Registrarse**: Funciona
- **Actualizar Perfil**: Funciona
- **Crear DAC**: Funciona
- **Donar a DAC**: **No funciona porque no está vinculado el liquidpledging con la base de datos.**
- Donar a Campaign
- Donar a Milestone
- **Crear Campaign**: Funciona
- Aceptar Nominación a Rol
- Rechazar Nominación a Rol
- Aprobar Delegación
- Rechazar Delegación
- Retirar Donación

## <a name="testing-delegate">Delegate</a>

Pruebas sobre los [casos de uso](Definicion-producto#product-definition-fig-delegate-usecase) de un *Delegate*.

- **Modificar DAC**: **No funciona. El botón de actualización queda deshabilitado.**
- **Cancelar DAC**: **No aparece el botón.**
- Delegar donación a Campaign
- Delegar donación a Milestone

## <a name="testing-campaign-manager">Campaign Manager</a>

Pruebas sobre los [casos de uso](Definicion-producto#product-definition-fig-campaign-manager-usecase) de un *Campaign Manager*.

- **Modificar Campaign**: Funciona
- **Cancelar Campaign**: **No funciona. La cambia el estado.**
- **Crear Milestone**: Funciona
- **Cancelar Milestone**: **No se encuentra el botón**.
- Financiar Milestone

## <a name="testing-campaign-reviewer">Campaign Reviewer</a>

Pruebas sobre los [casos de uso](Definicion-producto#product-definition-fig-campaign-reviewer-usecase) de un *Campaign Reviewer*.

- **Cancelar Campaign**: **No se encuentra el botón**.
- **Aprobar Milestone completo**: Funciona.
- **Rechazar Milestone completo**: **Permite hacerlo pero no impata el estado en la base de datos**.
- **Cancelar Milestone**: **No se encuentra el botón**.

## <a name="testing-milestone-manager">Milestone Manager</a>

Pruebas sobre los [casos de uso](Definicion-producto#product-definition-fig-milestone-manager-usecase) de un *Milestone Manager*.

- **Marcar Milestone completado**: Funciona pero no se puede adjuntar pruebas porque arroja un error cuando se agrega un item. [Issue #6](https://github.com/ACDI-Argentina/efem-dapp-ui/issues/6).
- **Cancelar Milestone**: **No se encuentra el botón**.

## <a name="testing-milestone-reviewer">Milestone Reviewer</a>

Pruebas sobre los [casos de uso](Definicion-producto#product-definition-fig-milestone-reviewer-usecase) de un *Milestone Reviewer*.

- **Aprobar Milestone completado**: Funciona pero no se puede adjuntar pruebas porque arroja un error cuando se agrega un item. [Issue #6](https://github.com/ACDI-Argentina/efem-dapp-ui/issues/6).
- **Rechazar Milestone completo**: **Permite hacerlo pero no impata el estado en la base de datos**.
- **Cancelar Milestone**: **No se encuentra el botón**.

## <a name="testing-milestone-recipient">Recipient</a>

Pruebas sobre los [casos de uso](Definicion-producto#product-definition-fig-recipient-usecase) de un *Recipient*.

- **Requerir pago de Milestone**: **El botón Colect pone el Milestone en estado Paid pero el pago en si se tiene  que hacer con el smart contract liquidpledging que no está completo**