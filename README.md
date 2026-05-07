# TF_MONGO - Exercício Prático de MongoDB

<div align="center">

[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![NoSQL](https://img.shields.io/badge/NoSQL-Database-blue?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Completo-brightgreen?style=flat-square)]()

*Modelagem NoSQL, Consultas e Framework de Agregação - Aprendizado Prático*

</div>

---

## 📚 Sobre o Projeto

Este repositório contém um **exercício prático completo** para consolidar conhecimentos em **MongoDB**, cobrindo:

- ✅ **Modelagem NoSQL** (Incorporação vs. Referência)
- ✅ **Consultas com Operadores JSON** (`$exists`, `$gte`, `$lt`, etc.)
- ✅ **Framework de Agregação** (Pipelines e Relatórios)

Ideal para estudantes e profissionais que desejam dominar conceitos fundamentais do MongoDB em aplicações reais.

---

## 📁 Estrutura do Projeto

```
TF_MONGO/
├── README.md                    # Este arquivo
├── exercicio_mongodb.md         # Exercício completo com respostas
└── exemplos/                    # (Futuro) Arquivos com scripts MongoDB
    ├── queries.js               # Consultas prontas
    ├── aggregation.js           # Pipelines de agregação
    └── data_models.js           # Modelos de dados
```

---

## 🎯 Conteúdo do Exercício

### Parte 1: Modelagem de Dados

**Tema:** Plataforma de Cursos Online

#### 📌 Incorporação (Embedding)
```javascript
// Um curso com módulos incorporados
{
  nome: "Python para Iniciantes",
  modulos: [
    { nome: "Introdução", duracao_horas: 10 },
    { nome: "Estruturas", duracao_horas: 15 }
  ]
}
```

**Por que é melhor para leitura?**
- Uma única consulta retorna tudo
- Sem necessidade de JOINs
- Mais rápido para leitura frequente

#### 🔗 Referência (Linking)
```javascript
// Instrutor em documento separado
{
  _id: ObjectId("..."),
  nome: "João Silva",
  email: "joao@example.com"
}

// Curso referencia instrutor
{
  nome: "Python para Iniciantes",
  instrutor_id: ObjectId("...")
}
```

**Quando referenciar?**
- Um instrutor ministra MUITOS cursos
- Dados que mudam independentemente
- Evita redundância e inconsistência

---

### Parte 2: Consultas e Filtros

#### Filtro de Existência - `$exists`
```javascript
// Encontrar clientes com email preenchido
db.clientes.find({ email: { $exists: true } })
```

#### Filtro de Comparação - `$gte`
```javascript
// Clientes com idade >= 21 anos
db.clientes.find({ idade: { $gte: 21 } })
```

#### Filtro Complexo - `$and`, `$lt`
```javascript
// São Paulo E idade < 30 anos
db.clientes.find({
  cidade: "São Paulo",
  idade: { $lt: 30 }
})
```

---

### Parte 3: Framework de Agregação

#### Pipeline de Relatório: Vendas por Categoria

```javascript
db.vendas.aggregate([
  // Filtrar vendas concluídas
  { $match: { status: "concluída" } },
  
  // Agrupar por categoria
  {
    $group: {
      _id: "$categoria",
      quantidade_total: { $sum: "$quantidade" },
      preco_total: { $sum: { $multiply: ["$quantidade", "$preco_unitario"] } }
    }
  },
  
  // Ordenar por quantidade
  { $sort: { quantidade_total: -1 } }
])
```

**Resultado:**
```javascript
[
  {
    _id: "Periféricos",
    quantidade_total: 26,
    preco_total: 3050.00
  },
  {
    _id: "Monitores",
    quantidade_total: 2,
    preco_total: 1600.00
  }
]
```

---

## 🛠️ Requisitos

- **MongoDB** 4.4+ instalado localmente ou acesso a MongoDB Atlas
- **MongoDB Compass** (opcional) - Para visualização de dados
- **MongoDB Shell** - Para executar comandos
- Conhecimentos básicos de JavaScript

---

## 🚀 Como Usar

### 1. Abrir o Documento Principal
```bash
# Abrir o arquivo markdown no seu editor
exercicio_mongodb.md
```

### 2. Conectar ao MongoDB
```bash
# Via Docker (opcional)
docker run -d -p 27017:27017 --name mongodb mongo

# Ou acesse MongoDB Atlas
# https://www.mongodb.com/cloud/atlas
```

### 3. Testar as Consultas
```bash
# Conectar ao shell MongoDB
mongosh

# Criar banco de dados
use plataforma_cursos

# Copiar e colar exemplos do arquivo exercicio_mongodb.md
```

---

## 📊 Operadores Principais

| Operador | Descrição | Exemplo |
|----------|-----------|---------|
| `$exists` | Verifica existência do campo | `{ email: { $exists: true } }` |
| `$gte` | Maior ou igual | `{ idade: { $gte: 21 } }` |
| `$lt` | Menor que | `{ idade: { $lt: 30 } }` |
| `$and` | E lógico | `{ $and: [cond1, cond2] }` |
| `$or` | OU lógico | `{ $or: [cond1, cond2] }` |
| `$match` | Filtrar agregação | `{ $match: { status: "ativo" } }` |
| `$group` | Agrupar documentos | `{ $group: { _id: "$categoria" } }` |
| `$sum` | Somar valores | `{ $sum: "$quantidade" }` |
| `$sort` | Ordenar resultados | `{ $sort: { valor: -1 } }` |

---

## 💡 Dicas de Estudo

### Integração vs. Referência - Árvore de Decisão

```
Relacionamento 1:N?
│
├─ Dados leem JUNTOS frequentemente? → ✅ INCORPORAR
│
├─ Dados mudam INDEPENDENTEMENTE? → 🔗 REFERENCIAR
│
└─ Dados podem ser MUITO GRANDES? → 🔗 REFERENCIAR
```

### Performance

- **Incorporação:** Melhor para leitura (1 consulta)
- **Referência:** Melhor para escrita (sem redundância)
- **Agregação:** Use `$match` cedo para filtrar documentos

### Casos Reais

- **E-commerce:** Produtos (1:N com categorias) - REFERENCIAR
- **Blog:** Posts com comentários (incorporados) - INCORPORAR
- **Rede Social:** Usuários com amigos (referência) - REFERENCIAR

---

## 📖 Recursos Adicionais

- [Documentação Oficial MongoDB](https://docs.mongodb.com/)
- [MongoDB University - Cursos Gratuitos](https://university.mongodb.com/)
- [MongoDB Atlas - Cloud Database](https://www.mongodb.com/cloud/atlas)
- [Aggregation Framework Docs](https://docs.mongodb.com/manual/reference/operator/aggregation/)

---

## ✨ Próximas Melhorias

- [ ] Adicionar scripts de exemplo em arquivos `.js`
- [ ] Criar testes para validar respostas
- [ ] Adicionar exercícios extras
- [ ] Incluir vídeo-tutoriais de cada seção

---

## 📝 Licença

Este material é fornecido para fins educacionais. Sinta-se livre para usar, modificar e compartilhar.

---

## 👤 Autor

**Desenvolvido como exercício prático de MongoDB**

*Data: Maio de 2026*

---

<div align="center">

**[⬆ Voltar ao Topo](#tf_mongo---exercício-prático-de-mongodb)**

</div>
