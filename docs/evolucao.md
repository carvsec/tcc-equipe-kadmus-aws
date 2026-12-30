# Evolução

Esta foi uma das minhas contribuições diretas no projeto, junto com a visão de futuro e a conclusão.

## De onde partimos

A primeira versão do desenho concentrava site e matrículas em uma estrutura simples, suficiente para validar a ideia, mas frágil em pico de acesso e exposta demais na borda.

## O que evoluiu

- Entrada única e protegida, com WAF e balanceador na frente da aplicação
- Aplicação elástica com Auto Scaling, respondendo ao pico de matrículas sem intervenção manual
- Distribuição em múltiplas zonas de disponibilidade, eliminando ponto único de falha na aplicação
- Banco de dados Multi-AZ, protegendo matrículas contra falha de zona
- Camadas sensíveis movidas para sub-redes privadas
- GuardDuty e CloudWatch incorporados ao desenho, trazendo detecção e observabilidade desde a base

## O que essa evolução ensina

Escalar sem proteger só amplia a superfície de ataque. Proteger sem escalar derruba o serviço no primeiro pico. O desenho final trata disponibilidade e segurança como o mesmo problema, resolvido na mesma arquitetura.
