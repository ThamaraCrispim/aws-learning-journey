# 08 — Exercícios autorais de revisão

Questões inéditas para praticar o conteúdo. Não são questões oficiais da AWS. Tente responder antes de abrir o gabarito.

1. Uma aplicação solicita uma previsão a um serviço remoto. Quem inicia a comunicação e quem executa o processamento?
2. Uma equipe precisa executar um cálculo pontual, mas não pretende comprar infraestrutura. Qual modelo de consumo é adequado?
3. Uma organização utiliza servidores locais integrados a serviços de nuvem. Qual modelo de implantação descreve essa solução?
4. Coloque em ordem, do maior ao menor: data center, região, servidor e zona de disponibilidade.
5. A operação alterna para outro recurso quando o principal falha. Qual o nome desse mecanismo?
6. Diferencie alta disponibilidade de tolerância a falhas.
7. Em uma instância EC2, quem é responsável por atualizar o sistema operacional convidado? E pela segurança física do data center?
8. Uma equipe quer evitar manter equipamentos físicos de rede e refrigeração. Qual benefício da nuvem está mais relacionado?
9. Desligar uma instância garante que todos os recursos deixaram de gerar cobrança? Justifique.
10. Por que ajustar capacidade sob demanda é diferente de apenas adicionar recursos permanentemente?

<details>
<summary>Gabarito comentado</summary>

1. O cliente solicita; o servidor processa e responde.
2. Pay-as-you-go, observando as regras de cobrança e a configuração adotada.
3. Híbrida.
4. Região → Zona de Disponibilidade → Data center → Servidor.
5. Failover.
6. Alta disponibilidade busca minimizar interrupções; tolerância a falhas busca continuar operando diante das falhas previstas.
7. Cliente: sistema operacional convidado do EC2. AWS: segurança física dos data centers.
8. Redução dos custos e esforços associados à operação e manutenção dos data centers.
9. Não. Recursos provisionados, como armazenamento, podem continuar gerando custos.
10. Capacidade ajustável evita precisar manter permanentemente recursos destinados aos picos; a elasticidade permite acompanhar as variações da demanda.

</details>

## Checklist de revisão

- [ ] Explicar cliente-servidor sem consultar as respostas.
- [ ] Diferenciar on-premises, cloud e hybrid.
- [ ] Relacionar os seis benefícios a situações concretas.
- [ ] Desenhar a hierarquia da infraestrutura AWS de memória.
- [ ] Distinguir alta disponibilidade, tolerância a falhas e failover.
- [ ] Explicar a responsabilidade compartilhada, incluindo o caso EC2.
