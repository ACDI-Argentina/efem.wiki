# Diseño

## Principios

On-Chain

Son los datos públicos que otorgan transparencia y manejo de fondos.

- donaciones
- compromisos (pledges)

Off-Chain

Datos de gestión y operativos internos necesarios para estructurar las donaciones y los fondos comprometidos.

- dacs
- campaings
- milestones


## Diferencias con Giveth

- Como se parte de b4H, se sigue el diseño de no contar con datos provenientes de la blockchain en DACs, Campaings y Milestone.

- Los datos de donaciones no se mantienen off-chain, sino que se llevan a on-chain. De esta manera se otorga trasparencia sobre las donaciones realizadas. No se mantiene cache off-chain.

- No se crean nuevos smart contracts por cada campaing o milestones. Debiera reducir costos.

## Trade offs