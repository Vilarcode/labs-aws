# S3 avançado: versionamento, logs e ciclo de vida

Laboratório prático de recursos avançados do Amazon S3: versionamento de objetos, registro de acessos (Access Logs) e regra de ciclo de vida com transição para armazenamento de arquivo (Glacier).

## O que foi feito

1. Criação do bucket principal e de um bucket separado para os Access Logs.
2. Ativação do registro de acessos (Access Logs) do bucket principal no bucket de logs.
3. Upload de arquivos e acesso ao objeto pela URL.
4. Ativação do versionamento, para manter versões anteriores dos objetos.
5. Criação de regra de ciclo de vida com transição dos objetos para o Amazon S3 Glacier após 30 dias.

## Aprendizados

- Versionamento no S3 como proteção contra sobrescrita e exclusão acidental.
- Access Logs para auditar quem acessa os objetos.
- Ciclo de vida e classes de armazenamento (Glacier) para reduzir custos de dados pouco acessados.
