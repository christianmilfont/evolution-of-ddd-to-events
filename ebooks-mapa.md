# Enterprise Integration Patterns
### A fundação da integração moderna

<img width="1280" height="669" alt="image" src="https://github.com/user-attachments/assets/1083215f-82fd-4614-a4be-4f47f0c58657" />

## O que o livro trouxe de pensamentos revolucionários?

- Ele introduziu patterns de mensageria reutilizáveis.

Exemplos:
```bash
Message Channel
Message Router
Aggregator
Splitter
Message Bus
Publish/Subscribe
```
- Hoje os sistemas que utilizam:
```bash
Kafka
RabbitMQ
SQS
Azure Service Bus
EventBridge
```
usam conceitos originados ou popularizados nesse livro.

---

# Event-Driven Systems
### A evolução natural para streaming e eventos
<img width="1567" height="842" alt="image" src="https://github.com/user-attachments/assets/bf7f1142-9f03-4b45-836f-c66c954a5a0f" />

## O que o livro trouxe de pensamentos revolucionários?

### “Eventos são a fonte da verdade.”


Mas:
```
histórico
estado
auditoria
replay
reconstrução de sistemas
```
- Ele populariza:
```
Event Sourcing
CQRS
Streaming Architecture
Kafka-centric systems
```

---

# Building Event-Driven Microservices
### A aplicação prática dos conceitos modernos
<img width="1627" height="711" alt="image" src="https://github.com/user-attachments/assets/99ef2562-9645-4aaa-a167-8606f0f36d66" />


## Grande questionamento

### “Microserviços independentes precisam mesmo se chamar diretamente?”

A resposta:
```
não necessariamente
eventos podem coordenar tudo
Atitude eficaz introduzida
Autonomia distribuída
```
Cada serviço:
```
possui seu domínio
reage a eventos
publica mudanças
evolui sozinho
```
Esse pensamento foi essencial para:
```
Uber
Netflix
LinkedIn
Amazon
```

---


# Designing Data-Intensive Applications
### A obra-prima da engenharia de sistemas distribuídos
<img width="1580" height="739" alt="image" src="https://github.com/user-attachments/assets/0450cfee-61a7-4489-aaeb-f1627e924972" />

## Grande questionamento

### “O que realmente acontece quando sistemas distribuem dados?”

Esse livro mostra:
```
porque sistemas falham
porque consistência é difícil
porque bancos distribuídos são complexos
Atitude eficaz introduzida
Pensamento sistêmico
```
Ele ensina a:
```
enxergar trade-offs
projetar para falha
entender consistência eventual
pensar em escala real
```
- É o livro que transforma:
```
desenvolvedor sênior
em
arquiteto de sistemas distribuídos
```
