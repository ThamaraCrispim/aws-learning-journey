# Caso conceitual — Análise de crédito em nuvem

**Objetivo:** conectar os fundamentos estudados com um cenário hipotético de análise de dados. Não descreve a infraestrutura real de qualquer empresa e não constitui implementação ou laboratório concluído.

Uma aplicação envia uma solicitação de previsão a um serviço. O serviço processa os dados autorizados, aplica um modelo hipotético e devolve uma resposta ao cliente.

```mermaid
flowchart LR
    C[Aplicação cliente] --> R[Recepção da requisição]
    R --> P[Processamento e previsão]
    P --> S[Resposta]
    S --> C
```

## Decisões conceituais

- Usar capacidade de processamento conforme a demanda, considerando custo e prazo.
- Avaliar distribuição entre AZs e mecanismos de recuperação conforme os requisitos de disponibilidade.
- Controlar permissões, proteger dados e criptografar quando aplicável.
- Monitorar custos e evitar recursos desnecessariamente provisionados.

## Próximos passos

- Aprender os serviços de processamento e armazenamento AWS.
- Implementar um protótipo com dados sintéticos.
- Registrar decisões, testes, resultados e limitações.
