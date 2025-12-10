---

# ✅ **2. `docs/arquitetura-netflix.md` — COMPLETO**

---

```markdown
# Arquitetura Distribuída da Netflix – Documento de Referência

## Visão Geral
A Netflix opera uma das maiores arquiteturas distribuídas do planeta, sustentando centenas de milhões de usuários simultâneos com baixíssima latência, alta disponibilidade e fortes mecanismos de personalização. Sua infraestrutura combina cloud AWS, microserviços, bancos distribuídos, sistemas de mensageria, mecanismos de resiliência e a CDN própria Open Connect.

---

## Principais Componentes

### 1. Microserviços
A aplicação é dividida em centenas de microserviços independentes, responsáveis por:
- catálogo,
- perfis,
- billing,
- recomendações,
- sessões,
- playback,
- métricas.

Cada serviço é isolado, escalável e pode ser implantado independentemente.

### 2. API Gateway (Zuul)
Responsável por:
- roteamento,
- autenticação,
- filtros de segurança,
- auditoria,
- controle de tráfego.

### 3. Eureka (Service Discovery)
Permite que microserviços:
- se registrem automaticamente,
- descubram a localização dos outros serviços,
- substituam instâncias falhas.

### 4. Hystrix (Resiliência)
Implementa:
- circuit breaker,
- fallback,
- timeouts,
- isolamento de threads.

Evita falhas em cascata.

### 5. Mensageria (Kafka)
Base do pipeline analítico e de eventos internos.  
Garante:
- alta vazão,
- ordering,
- tolerância a falhas.

### 6. Armazenamento Distribuído
- **Cassandra** – sessões, histórico
- **DynamoDB** – billing e dados críticos
- **S3** – conteúdo multimídia
- **Elasticsearch** – busca e logs

### 7. CDN Open Connect
Rede global proprietária usada para distribuir vídeos com latência mínima.

---

## Propriedades de Sistemas Distribuídos Observadas

| Propriedade | Como aparece na Netflix |
|-------------|--------------------------|
| Transparência de localização | Eureka oculta onde as instâncias estão |
| Tolerância a falhas | Replicação, circuit breakers, autoscaling |
| Concorrência | Vários serviços atendendo milhões de requisições |
| Replicação | Dados e serviços replicados globalmente |
| Escalabilidade | Horizontal massiva e automatizada |
| Consistência | Eventual na maioria dos dados |

---

## Conclusões
A Netflix exemplifica uma arquitetura distribuída moderna, altamente resiliente e escalável. Seus princípios influenciam diretamente práticas de engenharia utilizadas em sistemas de alta complexidade ao redor do mundo.