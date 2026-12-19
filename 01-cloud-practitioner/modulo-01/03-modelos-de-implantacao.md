# 03 — Modelos de implantação

| Modelo | Definição | Exemplo hipotético |
|---|---|---|
| On-premises | Infraestrutura operada localmente pela organização | Servidores próprios |
| Cloud | Recursos provisionados na nuvem | Ambiente de processamento na AWS |
| Hybrid | Integração entre infraestrutura local e nuvem | Banco local integrado a um serviço de análise em nuvem |

```mermaid
flowchart LR
    A[Infraestrutura local] -->|Integração autorizada| B[Serviços em nuvem]
```

**Regra de revisão:** se a empresa mantém parte da infraestrutura local e integra recursos de nuvem, trata-se de uma arquitetura híbrida.

A escolha depende de conformidade, segurança, latência, custos e necessidades técnicas.
