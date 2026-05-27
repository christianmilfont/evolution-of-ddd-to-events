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
DDD trouxe:
```bash
- linguagem ubíqua
- bounded contexts
- entidades ricas
- agregados
```



- O foco saiu de *Dados* para *Domínio*

## O problema que surgiu depois do DDD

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
