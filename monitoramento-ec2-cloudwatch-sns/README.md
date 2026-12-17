# Monitoramento de EC2 com CloudWatch e SNS

Laboratório prático de observabilidade na AWS: monitorar uma instância Amazon EC2, gerar carga de CPU e receber um alerta automático quando o uso passa do limite definido.

## Serviços utilizados

- **Amazon EC2**: instância Linux monitorada.
- **Amazon CloudWatch**: métricas e alarme de CPU.
- **Amazon SNS**: envio da notificação por e-mail.

## O que foi feito

1. Criação e acesso a uma instância EC2 Linux.
2. Geração de carga de CPU na instância com a ferramenta `stress-ng`.
3. Criação de um alarme no CloudWatch para utilização de CPU acima de 70%.
4. Configuração de um tópico do SNS com assinatura por e-mail como ação do alarme.

## Resultado

Com a carga gerada pelo `stress-ng`, o alarme do CloudWatch foi acionado e a notificação chegou por e-mail via SNS.

## Aprendizados

- Monitoramento e observabilidade de instâncias EC2 com CloudWatch.
- Criação de alarmes a partir de métricas e definição de limiares.
- Alertas automáticos com SNS, base para práticas de SRE.
