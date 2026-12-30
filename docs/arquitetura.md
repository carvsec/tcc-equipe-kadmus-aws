# Arquitetura

## Visão geral

A plataforma da Escola Tech Protagon roda em uma VPC segmentada, com a borda pública reduzida ao mínimo e as camadas sensíveis isoladas em sub-redes privadas.

## Fluxo de uma requisição

1. O aluno acessa o site e a requisição chega primeiro ao AWS WAF
2. O WAF inspeciona o tráfego e bloqueia padrões maliciosos conhecidos
3. O Application Load Balancer recebe o tráfego válido e escolhe uma instância saudável
4. A instância EC2 da camada de aplicação processa a página ou a matrícula
5. Os dados de matrícula são gravados no Amazon RDS MySQL
6. Métricas e logs de todas as camadas seguem para o Amazon CloudWatch
7. O Amazon GuardDuty analisa sinais da conta e da rede em busca de ameaças

## Camadas

### Borda

O WAF e o balanceador formam a única porta de entrada pública. Nenhum servidor de aplicação e nenhum banco de dados aceitam conexão direta da internet.

### Aplicação

Instâncias EC2 gerenciadas por Auto Scaling, distribuídas em sub-redes privadas de múltiplas zonas de disponibilidade. Em pico de matrículas, novas instâncias entram automaticamente. Em queda de demanda, a frota reduz e o custo acompanha o uso.

### Dados

Amazon RDS MySQL em configuração Multi-AZ, com instância principal e réplica síncrona em outra zona. Se a zona principal falhar, a réplica assume sem perda de matrículas confirmadas.

### Observabilidade e detecção

CloudWatch centraliza métricas, logs e alarmes de saúde e desempenho. GuardDuty monitora de forma contínua sinais de comprometimento, acesso anômalo e comunicação com destinos maliciosos.

## Decisões que importam

- Elasticidade na aplicação, porque matrícula tem pico previsível e custo fora do pico precisa cair
- Multi-AZ em aplicação e banco, porque uma zona fora do ar não pode derrubar a escola
- Sub-redes privadas para tudo que guarda ou processa dado de aluno
- Detecção e alarme desde o desenho inicial, e não como remendo posterior
