# Relatório Técnico – Análise, Modelagem e Experimentação de um Sistema Distribuído Contemporâneo

## 1. Introdução ao Sistema Escolhido

### 1.1. Contextualização  
A Netflix é um dos maiores sistemas distribuídos modernos, suportando mais de 260 milhões de usuários em escala global. Ela opera continuamente, 24 horas por dia, distribuindo conteúdo audiovisual de altíssima qualidade, com baixa latência e grande resiliência. Sua arquitetura distribuída é reconhecida como uma das mais avançadas do mundo, combinando microserviços, bancos de dados distribuídos, CDNs próprias, algoritmos de resiliência, sistemas de mensageria e pipelines de dados massivos.

A Netflix migrou anos atrás de um modelo monolítico para uma arquitetura totalmente distribuída e orientada a microserviços. Hoje, sua operação depende principalmente da infraestrutura AWS e da Open Connect (sua própria CDN mundial), além de dezenas de tecnologias colaborando para garantir disponibilidade, segurança e escalabilidade.

### 1.2. Componentes Principais  
- API Gateway (Zuul)  
- Service Discovery (Eureka)  
- Pipelines de dados (Kafka, Flink, Spark)  
- Microserviços independentes (catálogo, billing, recomendações, sessão etc.)  
- Open Connect CDN  
- Armazenamento distribuído (S3, Cassandra, DynamoDB)  
- Orquestração (Spinnaker)  
- Ferramentas de resiliência (Hystrix, Circuit Breaker)  

### 1.3. Cenário de Utilização  
A jornada de um usuário envolve múltiplas etapas distribuídas: login, listagem personalizada de filmes, recomendações baseadas em machine learning, seleção de conteúdo, entrega via CDN, ajuste adaptativo de qualidade e coleta contínua de telemetria. Cada etapa depende de dezenas de serviços paralelos.

---

## 2. Arquitetura e Modelos

### 2.1. Estilo Arquitetural  
A Netflix utiliza:
- Arquitetura **microservices**  
- Arquitetura **event-driven**  
- Arquitetura **cloud native**  
- Modelo **cliente-servidor distribuído**  
- Modelo **multicamadas**  

### 2.2. Modelo de Comunicação  
- Comunicação **assíncrona** (Kafka, eventos)  
- Comunicação **síncrona** (REST/gRPC entre microserviços)  
- Streaming com protocolos como HLS, DASH e QUIC  

### 2.3. Transparências do Sistema  
| Transparência | Como a Netflix lida |
|--------------|---------------------|
| Acesso       | APIs padronizadas ocultam implementação |
| Localização  | Eureka descobre serviços dinamicamente |
| Concorrência | Microserviços replicados atendendo requisições simultâneas |
| Migração     | Autoescalabilidade da AWS movimenta serviços sem interromper usuários |
| Falhas       | Hystrix, retries, circuit breakers, replicação |

---

## 3. Comunicação entre Processos

### 3.1. Mecanismos  
- REST com JSON  
- gRPC com Protobuf  
- Kafka para eventos e telemetria  
- Protocolos TCP/HTTP2/QUIC  
- WebSockets internos  

### 3.2. Serialização  
- JSON (serviços simples)  
- Protobuf (alta performance e baixo tamanho de payload)  
- Avro (pipelines de dados)  

### 3.3. Impacto no Desempenho  
- Comunicação assíncrona reduz acoplamento e melhora disponibilidade  
- Protobuf aumenta desempenho interno  
- Kafka garante tolerância a falhas e ordering  

---

## 4. Coordenação e Concorrência

### 4.1. Exclusão Mútua  
A Netflix evita locks pesados, preferindo:
- Sharding  
- Versionamento otimista  
- Arquitetura "shared-nothing"

### 4.2. Eleição de Coordenadores  
- Protocolos de consenso como Raft em alguns serviços críticos  
- Eureka para determinar instâncias saudáveis  

### 4.3. Sincronização de Relógios  
- Uso de NTP (clock físico)  
- HLC (Hybrid Logical Clock) em pipelines de dados  

### 4.4. Mecanismos de Coordenação  
- Hystrix para isolamento  
- Ribbon para load balancing  
- Zuul para governança  
- Pipelines Kafka para consistência temporal de eventos  

---

## 5. Consistência e Replicação

### 5.1. Modelos de Consistência  
- Predominância de **consistência eventual** (Cassandra, DynamoDB)  
- Consistência forte apenas em áreas críticas (billing, pagamentos)  

### 5.2. Replicação  
- Multirregião  
- Replicação de vídeos na CDN  
- Replicação de metadados em bancos distribuídos  

### 5.3. Impactos  
- Maior disponibilidade global  
- Latência reduzida  
- Possível divergência temporária (trade-off do CAP)  

---

## 6. Sistemas de Arquivos ou Bancos de Dados Distribuídos

### 6.1. Tecnologias  
- **Cassandra** → dados de usuários, sessões  
- **DynamoDB** → billing e segurança  
- **Amazon S3** → vídeos, artefatos persistentes  
- **ElasticSearch** → logs e busca  

### 6.2. Particionamento  
- Sharding automático em Cassandra  
- Particionamento por zonas geográficas na CDN  

### 6.3. Resiliência  
- Rebalanceamento automático  
- Replicação de alta durabilidade  
- Correção automática (read repair, hinted handoff)  

---

## 7. Middleware

### 7.1. Principais Middlewares  
- Kafka  
- Zuul (API Gateway)  
- Eureka (service registry)  
- Ribbon  
- Spinnaker  
- Hystrix  

### 7.2. Papel  
Eles garantem integração, resiliente operação contínua, governança e comunicação uniforme entre centenas de serviços.

---

## 8. Desempenho, Escalabilidade e Segurança

### 8.1. Escalabilidade  
- Horizontal (múltiplas instâncias)  
- Vertical (autoajuste de hardware AWS)  
- Escalabilidade automatizada por métricas  

### 8.2. Balanceamento  
- Ribbon (client-side)  
- ELB/ALB (server-side)  
- Open Connect reduzindo tráfego global  

### 8.3. Segurança  
- TLS 1.3  
- OAuth 2.0  
- Auditorias baseadas em machine learning  
- Zero Trust Architecture  

### 8.4. Gargalos e Trade-offs  
- Microserviços elevam latência  
- Consistência eventual exige tolerância a divergências  
- Manter observabilidade global é complexo e caro  

---

## 9. Experimento Prático com Docker

### 9.1. Objetivo  
Criar um ambiente distribuído simples com Redis replicado para observar:
- Replicação  
- Falha e ressincronização  
- Escalabilidade  
- Comunicação entre processos  

### 9.2. Metodologia  
Foi configurado um cluster com:
- 1 Redis Master  
- 2 Redis Slaves  

Utilizou-se Docker Compose, comandos Redis CLI e análise de logs.

### 9.3. Configuração (docker-compose.yml)  
```yaml
version: '3.8'
services:
  redis-master:
    image: redis:latest
    container_name: master
    ports:
      - "6379:6379"
    command: ["redis-server", "--appendonly", "yes"]

  redis-slave1:
    image: redis:latest
    container_name: slave1
    command: ["redis-server", "--replicaof", "master", "6379"]
    depends_on:
      - redis-master

  redis-slave2:
    image: redis:latest
    container_name: slave2
    command: ["redis-server", "--replicaof", "master", "6379"]
    depends_on:
      - redis-master