# 01 — Modelo cliente-servidor

O cliente solicita um serviço ou informação. O servidor recebe a solicitação, executa o processamento necessário e retorna a resposta.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    C->>S: Request (requisição)
    Note over S: Processamento
    S-->>C: Response (resposta)
```

Na analogia da cafeteria, o pedido representa a requisição; o barista prepara o café (processamento) e entrega o resultado (resposta).

## Aplicação prática

Uma aplicação de análise de crédito hipotética solicita a previsão de um modelo. O serviço recebe a requisição, executa o modelo e devolve o resultado.

A nuvem pode disponibilizar servidores acessíveis pela rede, com recursos dimensionáveis. Ela não substitui o modelo cliente-servidor e não se limita ao armazenamento.
