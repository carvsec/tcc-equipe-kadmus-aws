# Escola Tech Protagon na AWS

![Arquitetura AWS da Escola Tech Protagon](assets/arquitetura-kadmus.png)

Arquitetura AWS elástica e segura para o site e para as matrículas da Escola Tech Protagon.

Projeto final da Equipe Kadmus no curso AWS re/Start da Escola da Nuvem, de 15 de novembro a 15 de dezembro de 2026.

## O problema

A Escola Tech Protagon precisava de uma plataforma capaz de receber acessos e matrículas sem cair em picos de demanda e sem expor dados de alunos a riscos desnecessários.

## A solução

A arquitetura distribui o tráfego entre zonas de disponibilidade, escala a camada de aplicação conforme a demanda e mantém banco de dados e servidores fora do alcance direto da internet.

## Componentes principais

- AWS WAF na borda, filtrando requisições maliciosas antes de chegarem à aplicação
- Application Load Balancer distribuindo o tráfego entre instâncias saudáveis
- Auto Scaling com instâncias EC2 em sub-redes privadas e em múltiplas zonas de disponibilidade
- Amazon RDS MySQL Multi-AZ para os dados de matrículas, com réplica em outra zona
- Amazon GuardDuty monitorando ameaças de forma contínua
- Amazon CloudWatch com métricas, logs e alarmes para operação e resposta

## Segurança em camadas

- Rede segmentada, com camada pública mínima e aplicação e banco em sub-redes privadas
- Regras de acesso restritas por grupo de segurança, liberando apenas o tráfego necessário
- Proteção de borda com WAF e detecção contínua com GuardDuty
- Observabilidade com CloudWatch para enxergar anomalias cedo e reagir rápido
- Detalhes completos em [Segurança](docs/seguranca.md)

## Arquitetura

O desenho completo, o fluxo de uma requisição e as decisões de cada camada estão em [Arquitetura](docs/arquitetura.md).

## Evolução e visão de futuro

Minha contribuição direta no projeto foi a evolução da arquitetura, a visão de futuro e a conclusão. Esse material está em [Evolução](docs/evolucao.md) e em [Visão de futuro](docs/visao-de-futuro.md).

## Apresentação do TCC

A apresentação completa da Equipe Kadmus está em PDF e em imagens de cada slide.

[Apresentação completa em PDF](docs/TCC_Equipe_Kadmus.pdf)

[Slides da apresentação](docs/slides.md)

![Slide de abertura da apresentação](assets/slides/slide-01.png)

## Equipe Kadmus

- Pedro Carvalho
- Cleiton Saturnino Dos Santos
- Matheus Gobetti
- Simone Blasse
- Jonathan Rocha
- Henry Gabriel
- Palloma Lira
- Giovana Sampaio

## Créditos

Projeto do TCC da Equipe Kadmus. O repositório original da equipe segue como referência oficial do trabalho em conjunto.

[Repositório original da equipe](https://github.com/Gobettii/aws-scalable-resilient-infrastructure)

## Autor

Pedro Carvalho, Analista SOC Júnior Blue Team, Santos, São Paulo.

[LinkedIn](https://www.linkedin.com/in/pedroalvesc/) · [GitHub](https://github.com/carvsec)
