# Comandos de Teste — Cluster Redis com Docker

Este documento registra todos os comandos utilizados no experimento prático do trabalho de Sistemas Distribuídos. Ele demonstra a criação, manipulação, teste, simulação de falhas e escalabilidade de um cluster simples de Redis com Docker Compose.

---

## 1. Subindo o Cluster

Acesse a pasta do Docker:

```bash
cd docker

## 2. Inicie os conteineres
```bash
docker compose up -d

## 3. VErifique se os tres conteineres estao ativos:
```bash
docker ps

## 2. Teste d

inserir chave no master

docker exec -it master redis-cli SET teste "ola mundo"

Ler valor no slave1

docker exec -it slave1 redis-cli GET teste

Ler valor no slave2

docker exec -it slave2 redis-cli GET teste


resutlado esperado: Ambos retornam "ola mundo"

TESTE DE FALHA E RECUPERACAO

para um slave 

docker stop slave1

gravar nova chave no master

docker exec -it master redis-cli SET chave2 "teste falha"

iniciar o slave novamente

docker start slave1

confirmar ressincronizacao

docker exec -it slave1 redis-cli GET chave2


VISUALIZACAO DE LOGS

logs do master:

docker logs master

logs de um slave

docker slave 1


DERRUBANDO TODO O CLUSTER

docker compose down