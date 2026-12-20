# Lição 1 — Introdução ao Amazon EC2

**Status:** concluída.

## O que é Amazon EC2?

O Amazon Elastic Compute Cloud (EC2) disponibiliza capacidade de computação sob demanda por meio de instâncias. Uma instância é um servidor virtual em que podemos executar um sistema operacional, aplicações e tarefas de processamento, sem adquirir o servidor físico.

| Recurso | Para que serve |
|---|---|
| vCPU (CPU virtual) | Executar instruções, cálculos e programas. |
| RAM | Manter informações temporárias acessíveis durante a execução. |
| Armazenamento | Gravar arquivos e outros dados. Pode persistir fora da instância, dependendo do tipo e da configuração. |
| Rede | Permitir a comunicação e a transferência de dados entre sistemas. |

## Como utilizar uma instância

```mermaid
flowchart LR
    A["Computador local"] -->|Conexão remota autorizada| B["Instância EC2"]
    B --> C["Executa scripts e aplicações"]
    C --> D["Resultados"]
    D --> A
```

1. Definir o tipo de instância (capacidade de computação, RAM e demais recursos).
2. Escolher a imagem de máquina, AMI, que fornece o sistema operacional e outras configurações iniciais.
3. Configurar armazenamento, rede, regras de segurança e uma forma autorizada de autenticação.
4. Iniciar a instância, conectar-se e executar as tarefas.

Para uma instância Linux, a conexão pode ser feita por SSH (*Secure Shell*), usando as credenciais e permissões adequadas. A chave privada deve ser protegida e nunca enviada ao GitHub. Se for usar SSH direto, restrinja a origem da conexão ao IP autorizado; para estudos, prefira um laboratório com ambiente controlado.

## EC2 versus infraestrutura local

| Infraestrutura local (on-premises) | Amazon EC2 |
|---|---|
| Comprar e instalar servidores físicos | Provisionar servidores virtuais |
| Investimento antecipado em equipamento | Capacidade contratada conforme a demanda |
| Manutenção da infraestrutura física pela organização | Infraestrutura física operada pela AWS |
| Capacidade condicionada ao equipamento disponível | Diferentes configurações e capacidade ajustável |

A economia depende da configuração, dos preços e da carga de trabalho.

## Multilocação (multi-tenancy)

Várias instâncias podem compartilhar um mesmo servidor físico. Cada ambiente virtual é isolado; compartilhar o host não dá a uma empresa acesso aos dados da outra.

```mermaid
flowchart TB
    H["Host físico AWS"] --> V1["Instância A — ambiente isolado"]
    H --> V2["Instância B — ambiente isolado"]
    H --> V3["Instância C — ambiente isolado"]
```

O isolamento depende da virtualização e dos controles de segurança. As credenciais controlam o acesso autorizado às instâncias. Isso se conecta ao modelo de responsabilidade compartilhada estudado no Módulo 1.

## Estados e cobrança

| Estado | O que significa | Cobrança de computação sob demanda |
|---|---|---|
| Running | Instância em execução, mesmo que esteja ociosa | Sim |
| Stopped | Instância parada e passível de reinício, quando suportado | Não |
| Terminated | Instância encerrada definitivamente | Não |

**Atenção:** armazenamento EBS, endereços IP públicos e outros recursos podem continuar gerando custos separadamente. Compromissos de preço, como Savings Plans ou Reserved Instances, também seguem suas próprias condições.

Exemplo fictício: uma instância ficou ligada por oito horas, mas executou um script durante apenas duas. O tempo de computação cobrado no modelo sob demanda corresponde às oito horas, não às duas horas de execução do script.

## Aplicação em análise de dados e crédito

Imagine uma análise com dez milhões de registros que não cabe na RAM de um notebook. Uma instância com memória e recursos adequados permitiria processar os dados remotamente e encerrar o uso computacional ao final. É necessário estimar custo total e avaliar se o código pode ser otimizado antes de aumentar a máquina.

Os exemplos são conceituais; para prática, usar somente bases públicas ou sintéticas.

## Revisão ativa

- Se a RAM é insuficiente, que parâmetro deve ser alterado?
- O que significa multilocação e por que as instâncias não compartilham os dados?
- Oito horas de instância ligada, duas de código em execução: quanto tempo de computação sob demanda foi utilizado?
- Por que parar a instância não garante que todos os custos acabaram?

<details>
<summary>Respostas comentadas</summary>

1. Escolher um tipo/tamanho de instância com mais RAM; não é necessário trocar o sistema operacional por esse motivo.
2. Instâncias compartilham infraestrutura física, mas funcionam em ambientes virtualizados isolados com controles de acesso.
3. Oito horas.
4. Armazenamento e outros recursos provisionados podem continuar sendo cobrados.

</details>

## Referências

- [Amazon EC2 — visão geral](https://aws.amazon.com/ec2/)
- [Ciclo de vida das instâncias](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [Conexão a instâncias Linux por SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)
