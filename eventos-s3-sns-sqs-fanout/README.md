# Eventos com fan-out: S3, SNS e SQS

Laboratório prático de arquitetura orientada a eventos na AWS, no padrão fan-out: um evento no Amazon S3 é publicado em um tópico do Amazon SNS e distribuído para mais de um destino ao mesmo tempo.

## Arquitetura

Amazon S3 (eventos `ObjectCreated` e `ObjectRemoved`) → Amazon SNS → Amazon SQS e e-mail

- **Amazon SQS**: recebe as mensagens para auditoria, com Raw Message Delivery ativado.
- **E-mail**: recebe o alerta imediato de cada evento.

## O que foi feito

1. Configuração de notificações de eventos no bucket do S3 (`ObjectCreated` e `ObjectRemoved`) apontando para o tópico do SNS.
2. Criação do tópico do SNS como ponto central de distribuição (fan-out).
3. Assinatura da fila do SQS no tópico, com Raw Message Delivery, para registrar os eventos para auditoria.
4. Assinatura de e-mail no tópico para alerta imediato.
5. Ajuste das políticas de recurso (Resource Policies) do IAM com condição `SourceArn`, seguindo o princípio do menor privilégio: só o tópico autorizado pode entregar mensagens à fila.

## Aprendizados

- Arquitetura orientada a eventos e padrão fan-out com SNS.
- Diferença entre alerta imediato (e-mail) e registro para auditoria (SQS).
- Segurança com IAM: Resource Policies, condição `SourceArn` e menor privilégio.
