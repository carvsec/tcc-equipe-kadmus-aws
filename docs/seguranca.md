# Segurança

## Princípio

Segurança em camadas, com cada controle cobrindo uma falha possível do controle anterior.

## Controles aplicados

### Borda protegida

O AWS WAF filtra requisições antes da aplicação, com regras contra padrões comuns de ataque web, como injeção e exploração de falhas conhecidas.

### Rede segmentada

A VPC separa camada pública, camada de aplicação e camada de dados. Grupos de segurança liberam apenas o tráfego estritamente necessário entre camadas, e o banco aceita conexão somente a partir da aplicação.

### Detecção contínua

O Amazon GuardDuty observa a conta e a rede sem agente instalado, gerando achados priorizados por severidade para investigação.

### Observabilidade

O Amazon CloudWatch reúne métricas e logs com alarmes, permitindo perceber anomalia de tráfego, erro de aplicação e tentativa de abuso em tempo útil de resposta.

### Resiliência como controle de segurança

Auto Scaling e Multi-AZ reduzem o impacto de falha e de sobrecarga, inclusive em cenário de tráfego abusivo, mantendo o serviço disponível para alunos legítimos.

## Limites honestos do projeto

- Projeto de formação, desenhado e validado em ambiente de estudo
- Sem dados reais de alunos em nenhum teste
- Endurecimento adicional recomendado antes de produção está descrito na visão de futuro
