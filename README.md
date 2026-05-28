# A evolução de Domain-Driven Design até Event Storming

### Aconteceu porque os sistemas ficaram cada vez mais:
```bash
- distribuídos
- complexos
- orientados a domínio
- difíceis de alinhar com o negócio
```

## O nascimento do DDD:
Antes do DDD:
```bash
- sistemas eram centrados em banco de dados
- arquitetura CRUD dominava
- classes representavam tabelas
- negócio era mal representado
```

- O código virava:
```Java
ClienteDAO
PedidoDAO
ProdutoDAO
```

### Gatilho principal
“Por que software empresarial não representa o negócio de verdade?”

- Eric Evans percebeu:
```

devs e especialistas de negócio falavam línguas diferentes
modelos técnicos não refletiam processos reais
```

DDD trouxe:
```bash
- linguagem ubíqua
- bounded contexts
- entidades ricas
- agregados
```

## A trajetória evolutiva dos 4 livros
### Linha do tempo conceitual
### Enterprise Integration Patterns

“Como sistemas conversam?”

---

### Event-Driven Systems

“E se eventos forem o centro do sistema?”

---

### Building Event-Driven Microservices

“Como construir serviços independentes usando eventos?”

---

### Designing Data-Intensive Applications

“Como tudo isso escala globalmente com consistência e confiabilidade?”

---



## O problema que surgiu depois do DDD
- O foco saiu ded dados para domínio.

---

### DDD considerado como poderoso

#### MAS, como tudo, persistia problemas ao redor: 

- Implementar isso na prática era MUITO difícil.

- As equipes tinham problemas:
```bash
- entender domínios complexos
- descobrir bounded contexts
- alinhar eventos de negócio
- conversar com stakeholders
- Novo gatilho
```

### “Como descobrir o domínio corretamente?”

Porque modelar no papel:
```bash
- UML
- diagramas técnicos
- documentação formal
```

- não funcionava bem para colaboração.

## Surgimento dos microserviços
### Microservices Architecture

Quando microserviços cresceram:
```
DDD virou praticamente obrigatório
bounded contexts ficaram essenciais
```

### Gatilho importante
- Com o resultado trazendo "distributed monolith" DDD precisava de uma forma:
```
visual
colaborativa
rápida
orientada a negócio
```

## A ascensão da arquitetura orientada a eventos

Com:
```
Kafka
streams
sistemas reativos
```

- as empresas começaram a perceber:

“O negócio é uma sequência de eventos.”

### Com isso, a modelagem passou de Entidade e tabela para *Fluxos de Comportamento*


## O nascimento do Event Storming
Alberto Brandolini
O grande insight

- Brandolini percebeu:

“Eventos de negócio são a melhor forma de entender um domínio.”

Porque:
```
todo mundo entende eventos
negócio pensa em acontecimentos
eventos revelam processos ocultos
```

## O gatilho definitivo

As empresas tinham:
```

reuniões improdutivas
documentos inúteis
UML difícil
desalinhamento entre negócio e tecnologia
```

Então surgiu:

## uma modelagem colaborativa baseada em eventos.
