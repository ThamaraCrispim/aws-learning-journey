# Lição 2 — Tipos de instâncias do Amazon EC2

**Status:** concluída.

## Escolher recursos para cada carga de trabalho

Um tipo de instância define uma combinação de recursos computacionais. O melhor tipo não é necessariamente o mais potente ou mais caro; depende do gargalo da tarefa (*workload*).

| Recurso | O que avaliar | Exemplo hipotético |
|---|---|---|
| CPU | Número de vCPUs, desempenho e compatibilidade | Cálculos que exigem muito processamento. |
| Memória RAM | Quantidade de dados e estruturas que precisam ficar na memória | Junções e agregações grandes em R/Python. |
| Armazenamento | Capacidade, latência e velocidade de leitura/escrita | Processamento de arquivos volumosos. |
| Rede | Capacidade e desempenho na comunicação | Transferir dados ou distribuir tarefas entre máquinas. |

## Categorias principais de instâncias

Visão geral fundamentada na documentação oficial da AWS, usada como complemento à lição.

| Categoria | Prioridade | Possível aplicação |
|---|---|---|
| Uso geral (General purpose) | Equilíbrio entre CPU, RAM e rede | Uma aplicação web ou análise exploratória de porte moderado. |
| Otimizada para computação (Compute optimized) | Desempenho do processador | Simulação, cálculo intensivo ou processamento em lote limitado pela CPU. |
| Otimizada para memória (Memory optimized) | Maior disponibilidade de RAM em relação ao perfil da instância | Grandes conjuntos de dados mantidos em memória. |
| Otimizada para armazenamento (Storage optimized) | Desempenho de leitura e escrita em armazenamento local | Tarefas com operações intensivas de disco. |
| Computação acelerada (Accelerated computing) | Aceleradores, como GPUs | Treinamento de modelos que aproveitam aceleração de hardware. |

Há outras categorias, incluindo computação de alto desempenho (HPC). A categoria é apenas o primeiro filtro; confirme as especificações e a disponibilidade do tipo na região de interesse.

## Exemplo prático: modelagem com grandes bases

Se um script em R precisa carregar uma base extensa na memória para realizar um join, o gargalo pode ser RAM. Nesse cenário, vale avaliar uma instância otimizada para memória. Porém, a quantidade de registros sozinha não determina a memória necessária: número de colunas, tipos de dados, cópias intermediárias e algoritmo também importam.

Se a memória é suficiente, mas a execução está limitada pelo processador, uma configuração otimizada para computação pode fazer mais sentido.

Para modelos de machine learning, GPUs não são sempre necessárias: depende do algoritmo, da biblioteca utilizada e do volume de trabalho.

```mermaid
flowchart TB
    A["Identificar o principal gargalo"] --> B["CPU: cálculo intensivo"]
    A --> C["RAM: dados em memória"]
    A --> D["Disco: leitura/escrita"]
    A --> E["GPU: algoritmo acelerável"]
    A --> F["Rede: transferência"]
    B --> G["Avaliar compute optimized"]
    C --> H["Avaliar memory optimized"]
    D --> I["Avaliar storage optimized"]
    E --> J["Avaliar accelerated computing"]
    F --> K["Comparar especificação de rede"]
```

## Desempenho de rede — revisão complementar

| Termo | Significado | Como interpretar |
|---|---|---|
| Bandwidth | Largura de banda | Capacidade do canal para transportar dados por unidade de tempo. |
| Throughput | Vazão efetiva | Quantidade de dados realmente transferida por unidade de tempo. |
| Latency | Latência | Tempo de demora de uma comunicação; depende de como é medida. |
| Packet loss | Perda de pacotes | Proporção de pacotes enviados que não chega ao destino. |

Exemplo hipotético: um canal pode suportar 1 Gbit/s, mas transferir efetivamente 600 Mbit/s durante uma tarefa. A largura de banda representa a capacidade; o throughput representa o desempenho observado. Essas métricas podem influenciar o tempo de envio de arquivos ao servidor e a comunicação entre instâncias.

## Vocabulário técnico em inglês

Pronúncias aproximadas para falantes de português; pratique com áudio em inglês.

| Termo | Pronúncia aproximada | Tradução |
|---|---|---|
| Instance | ÍN-stâns | Instância |
| Instance type | ÍN-stâns táip | Tipo de instância |
| Compute | kâm-PIÚT | Computação |
| Memory | MÉ-mâ-ri | Memória |
| Storage | STÓ-ridj | Armazenamento |
| Workload | UÂRK-lôud | Carga de trabalho |
| Optimized | ÓP-tâ-maizd | Otimizado |
| Bandwidth | BÉND-uídth | Largura de banda |
| Throughput | THRÚ-put | Vazão efetiva |
| Latency | LÊI-tân-si | Latência |
| Packet loss | PÉ-kêt lós | Perda de pacotes |

Padrões de sons: em *through*, o grupo **th** é produzido com a língua entre os dentes, seguido do som de “u” longo; *type* possui o ditongo “ai”; em *optimized*, o final *-ed* tem som de d após o som sonoro de z.

## Exercícios autorais

1. Um join em R estoura a memória RAM. Qual recurso e categoria devem ser avaliados primeiro?
2. Um cálculo numérico ocupa intensamente a CPU, mas a RAM está suficiente. Qual categoria pode atender melhor à tarefa?
3. O que diferencia a capacidade teórica da rede da taxa de transferência observada?
4. Todo modelo de machine learning precisa de GPU? Justifique.
5. Se eu preciso de mais RAM, devo trocar o sistema operacional ou avaliar um tipo/tamanho de instância diferente?

<details>
<summary>Gabarito comentado</summary>

1. RAM e instâncias otimizadas para memória; verificar também a eficiência do código.
2. Instâncias otimizadas para computação.
3. Bandwidth é a capacidade; throughput é a vazão efetivamente obtida.
4. Não. Depende do algoritmo e do suporte à aceleração.
5. Avaliar um tipo/tamanho de instância que ofereça mais memória.

</details>

## Referências

- [Tipos de instância EC2](https://aws.amazon.com/ec2/instance-types/)
- [Especificações dos tipos de instância](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-type-specifications.html)
