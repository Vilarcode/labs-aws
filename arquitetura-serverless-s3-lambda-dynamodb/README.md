# Arquitetura serverless: S3, API Gateway, Lambda e DynamoDB

Laboratório prático de arquitetura serverless na AWS: um jogo da memória com ranking compartilhado, em que o resultado de cada partida é gravado na nuvem.

## Arquitetura

Usuário → Amazon S3 (Static Website Hosting) → Amazon API Gateway → AWS Lambda → Amazon DynamoDB

- **Amazon S3**: hospeda o frontend como site estático.
- **Amazon API Gateway**: expõe a API REST que recebe o resultado do jogo.
- **AWS Lambda**: processa a requisição e grava o resultado, com role do IAM própria.
- **Amazon DynamoDB**: tabela NoSQL com partition key `playerId` e sort key `gameId`.
- **AWS IAM**: role de execução da Lambda com as permissões necessárias.

## O que foi feito

1. Criação do bucket no S3 com Static Website Hosting e publicação do frontend.
2. Jogo da memória no navegador (pares, tentativas, tempo e pontuação).
3. Criação da tabela no DynamoDB (partition key `playerId`, sort key `gameId`).
4. Criação da role do IAM para a Lambda.
5. Função Lambda que grava o resultado da partida no DynamoDB.
6. API Gateway com rota `POST /resultado` integrada à Lambda.
7. Deploy da API no stage `prod`.
8. Integração do frontend com a API pelo arquivo `config.js`.

## Resultado

O ranking do jogo ficou persistido no DynamoDB: ao terminar uma partida, o frontend envia o resultado para a API e ele é gravado na tabela.

## Aprendizados

- Arquitetura serverless na AWS (S3, API Gateway, Lambda e DynamoDB).
- IAM e permissões de execução para funções Lambda.
- APIs REST com API Gateway (rotas, integração e deploy em stage).
- Modelagem NoSQL básica no DynamoDB.
- Diagramação da arquitetura com draw.io.
