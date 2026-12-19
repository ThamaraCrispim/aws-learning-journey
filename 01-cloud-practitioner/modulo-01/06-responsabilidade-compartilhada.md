# 06 — Modelo de responsabilidade compartilhada

A segurança na AWS é dividida entre provedor e cliente.

| AWS — Segurança DA nuvem | Cliente — Segurança NA nuvem |
|---|---|
| Data centers e segurança física | Proteção dos dados e das aplicações |
| Hardware e infraestrutura de rede | Identidades e permissões |
| Infraestrutura de virtualização | Configuração dos recursos |
| Operação da infraestrutura subjacente | Criptografia do lado do cliente |
| | Patches do sistema operacional convidado quando se utiliza EC2 |

A divisão varia de acordo com o serviço escolhido. Em serviços mais gerenciados, a AWS assume responsabilidades adicionais sobre a infraestrutura e o software subjacente.

## Exemplo hipotético

Uma aplicação expõe dados porque suas permissões foram configuradas incorretamente. A gestão dessas permissões faz parte da responsabilidade do cliente.

**Memorização:** security **OF** the cloud = AWS; security **IN** the cloud = cliente.

[Referência oficial](https://aws.amazon.com/compliance/shared-responsibility-model/)
