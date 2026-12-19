# 05 — Infraestrutura global da AWS

A AWS distribui a infraestrutura por regiões geográficas. Uma região reúne várias Zonas de Disponibilidade (AZs) isoladas, e uma AZ contém um ou mais data centers. As AZs possuem infraestrutura de energia e rede independente.

```mermaid
flowchart TB
    G[Infraestrutura global AWS] --> R["Região (ex.: São Paulo)"]
    R --> A[AZ A]
    R --> B[AZ B]
    R --> C[AZ C]
    A --> D1[Um ou mais data centers]
    B --> D2[Um ou mais data centers]
    C --> D3[Um ou mais data centers]
```

Diagrama conceitual, sem representar a topologia física exata de uma região.

## Conceitos

| Termo | Significado |
|---|---|
| Alta disponibilidade (High Availability) | Manter um serviço acessível com o menor tempo de interrupção possível. |
| Tolerância a falhas (Fault Tolerance) | Continuar operando apesar de falhas previstas dos componentes, dentro das condições de projeto. |
| Redundância (Redundancy) | Ter mais de um recurso capaz de atender à necessidade de operação. |
| Failover | Transferir a operação para um recurso alternativo quando o principal falha. |
| Resiliência (Resilience) | Capacidade de resistir a falhas e recuperar-se. |

## Multi-AZ e multi-region

Distribuir componentes entre AZs pode reduzir o risco de interrupção causada por uma falha localizada. Para cenários de desastre regional, uma solução multi-região pode oferecer estratégias adicionais de recuperação, se projetada e configurada adequadamente.

```mermaid
flowchart TB
    U[Cliente] --> L[Distribuição de tráfego]
    L -. AZ indisponível .-> A[Servidor em AZ A]
    L --> B[Servidor em AZ B operacional]
```

Nenhuma arquitetura garante disponibilidade absoluta. O comportamento depende do serviço, das dependências, da replicação e da estratégia de recuperação.
