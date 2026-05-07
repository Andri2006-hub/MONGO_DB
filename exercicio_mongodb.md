# Exercício Prático: Modelagem e Consultas em MongoDB

---

## Parte 1: Modelagem de Dados

### 1.1 - INCORPORAÇÃO (Embedding)

#### Documento de Curso com Módulos Incorporados

```javascript
// Coleção: cursos
db.cursos.insertOne({
  _id: ObjectId("60d5ec49c1234567890abcde"),
  nome: "Python para Iniciantes",
  descricao: "Aprenda Python do zero",
  instrutor_id: ObjectId("60d5ec49c1234567890abcdf"),
  preco: 149.90,
  data_criacao: ISODate("2024-01-15"),
  modulos: [
    {
      modulo_id: 1,
      nome: "Introdução ao Python",
      duracao_horas: 10,
      topicos: ["Variáveis", "Tipos de Dados", "Operadores"]
    },
    {
      modulo_id: 2,
      nome: "Estruturas de Controle",
      duracao_horas: 15,
      topicos: ["If/Else", "Loops", "Break/Continue"]
    },
    {
      modulo_id: 3,
      nome: "Funções e Módulos",
      duracao_horas: 12,
      topicos: ["Definição de Funções", "Parâmetros", "Retorno"]
    }
  ],
  avaliacoes: [
    { usuario_id: ObjectId("..."), nota: 5, comentario: "Excelente!" },
    { usuario_id: ObjectId("..."), nota: 4, comentario: "Muito bom" }
  ]
})
```

#### Por que Incorporação é Melhor para Leitura?

**✅ Vantagens:**

1. **Menos Consultas ao Banco**: Uma única consulta retorna TUDO que você precisa
   ```javascript
   // Uma consulta = todos os dados do curso + módulos
   db.cursos.findOne({ _id: ObjectId("...") })
   ```

2. **Melhor Performance**: Sem necessidade de JOINs (operação custosa)
   - Banco de dados relacional: Consultar curso + juntar com tabela de módulos
   - MongoDB com incorporação: Dados já estão juntos

3. **Atomicidade**: Atualizar curso e módulos é uma operação atômica
   ```javascript
   // Atualiza tudo de uma vez - sem inconsistência
   db.cursos.updateOne(
     { _id: ObjectId("...") },
     { $set: { "modulos.0.nome": "Novo Nome" } }
   )
   ```

4. **Casos de Uso Ideais**:
   - Dados que são lidos juntos frequentemente
   - Dados que não mudam independentemente
   - Relacionamentos 1-para-poucos (1 curso com vários módulos)

---

### 1.2 - REFERÊNCIA (Linking)

#### Documento do Instrutor (Coleção Separada)

```javascript
// Coleção: instrutores
db.instrutores.insertOne({
  _id: ObjectId("60d5ec49c1234567890abcdf"),
  nome: "João Silva",
  email: "joao@example.com",
  telefone: "(11) 98765-4321",
  especialidades: ["Python", "JavaScript", "Data Science"],
  data_cadastro: ISODate("2023-06-01"),
  biografia: "10 anos de experiência em desenvolvimento...",
  ativo: true
})
```

#### Documento de Curso com Referência ao Instrutor

```javascript
// Coleção: cursos
db.cursos.insertOne({
  _id: ObjectId("60d5ec49c1234567890abcde"),
  nome: "Python para Iniciantes",
  descricao: "Aprenda Python do zero",
  instrutor_id: ObjectId("60d5ec49c1234567890abcdf"),  // ← REFERÊNCIA!
  preco: 149.90,
  data_criacao: ISODate("2024-01-15"),
  modulos: [
    { modulo_id: 1, nome: "Introdução", duracao_horas: 10 },
    { modulo_id: 2, nome: "Estruturas", duracao_horas: 15 }
  ]
})
```

#### Quando é Preferível Referenciar?

**✅ Cenários para Referência:**

1. **Um-para-Muitos (1:N) com dados que mudam independentemente**
   - 1 Instrutor ministra MUITOS Cursos
   - Se copiar dados do instrutor em cada curso: atualizar nome dele = atualizar em todos os cursos (redundância!)
   ```javascript
   // Problema se tivesse dados do instrutor em cada curso:
   // Instrutor "João" mudou de email → precisa atualizar 50 cursos!
   ```

2. **Dados Grandes ou que Crescem**
   - Instrutor tem 1000 certificações/cursos anteriores
   - Não faz sentido copiar tudo em cada documento de curso

3. **Dados que são Atualizados Frequentemente**
   ```javascript
   // Consulta para pegar instrutor de um curso (1 consulta extra, mas eficiente)
   let curso = db.cursos.findOne({ _id: ObjectId("...") })
   let instrutor = db.instrutores.findOne({ _id: curso.instrutor_id })
   
   // Agora qualquer atualização do instrutor é feita UMA VEZ
   db.instrutores.updateOne(
     { _id: ObjectId("...") },
     { $set: { email: "novo@example.com" } }
   )
   ```

4. **Flexibilidade de Consultas**
   - Buscar todos os cursos de um instrutor sem duplicação de dados
   - Buscar instrutores mais populares (por número de cursos)

**📊 Comparação Rápida:**

| Aspecto | Incorporação | Referência |
|---------|-------------|-----------|
| **Consultas** | 1 consulta (mais rápido) | 2+ consultas (mais lento) |
| **Redundância** | Dados duplicados | Sem redundância |
| **Atualização** | Afeta 1 documento | Atualiza centralmente |
| **Melhor para** | Dados relacionados que leem juntos | Dados compartilhados/reutilizáveis |

---

## Parte 2: Consultas e Filtros

### 2.1 - Filtro de Existência com `$exists`

#### Encontrar Clientes com Email Preenchido

```javascript
// Sintaxe básica
db.clientes.find({ email: { $exists: true } })

// Para encontrar clientes SEM email:
db.clientes.find({ email: { $exists: false } })

// Exemplo completo com múltiplas condições:
db.clientes.find({
  email: { $exists: true },
  email: { $ne: "" }  // Também não vazio
})
```

**O que faz:**
- `$exists: true` → Campo existe no documento
- `$exists: false` → Campo não existe

**Casos de Uso:**
```javascript
// Encontrar clientes com telefone para enviar SMS
db.clientes.find({ telefone: { $exists: true } })

// Encontrar registros incompletos
db.clientes.find({ 
  nome: { $exists: false },
  email: { $exists: false }
})
```

---

### 2.2 - Filtro de Comparação com `$gte`

#### Encontrar Clientes com Idade ≥ 21 Anos

```javascript
// Operadores de Comparação:
// $eq  = igual
// $ne  = não igual
// $gt  = maior que
// $gte = maior ou igual (NOSSO CASO)
// $lt  = menor que
// $lte = menor ou igual

// Encontrar maiores de idade (≥ 21 anos)
db.clientes.find({ idade: { $gte: 21 } })

// Exemplos adicionais:
db.clientes.find({ idade: { $gte: 21, $lte: 65 } })  // Entre 21 e 65

// Com projeção (mostrar apenas alguns campos)
db.clientes.find(
  { idade: { $gte: 21 } },
  { nome: 1, email: 1, idade: 1 }  // Mostrar apenas estes campos
)

// Ordenar por idade (decrescente)
db.clientes.find({ idade: { $gte: 21 } }).sort({ idade: -1 })
```

---

### 2.3 - Filtro Complexo com `$and` e `$lt`

#### Encontrar Clientes de São Paulo COM Idade < 30 Anos

```javascript
// Opção 1: Operador $and (explícito)
db.clientes.find({
  $and: [
    { cidade: "São Paulo" },
    { idade: { $lt: 30 } }
  ]
})

// Opção 2: Virgula implica AND (mais simples e preferida)
db.clientes.find({
  cidade: "São Paulo",
  idade: { $lt: 30 }
})

// Com mais condições:
db.clientes.find({
  cidade: "São Paulo",
  idade: { $lt: 30 },
  email: { $exists: true },
  ativo: true
})

// Usando $or para alternativas:
db.clientes.find({
  $or: [
    { cidade: "São Paulo" },
    { cidade: "Rio de Janeiro" }
  ],
  idade: { $lt: 30 }
})
```

#### Estrutura de Exemplo dos Documentos:

```javascript
db.clientes.insertMany([
  {
    _id: ObjectId("..."),
    nome: "Ana Silva",
    email: "ana@example.com",
    idade: 25,
    cidade: "São Paulo",
    ativo: true
  },
  {
    _id: ObjectId("..."),
    nome: "Bruno Costa",
    email: "bruno@example.com",
    idade: 35,
    cidade: "São Paulo",
    ativo: true
  },
  {
    _id: ObjectId("..."),
    nome: "Carla Lima",
    email: "carla@example.com",
    idade: 28,
    cidade: "Rio de Janeiro",
    ativo: true
  }
])

// Resultado: { Ana Silva, 25, São Paulo }
```

---

## Parte 3: Estrutura de Agregação (Relatórios)

### 3.1 - Pipeline de Agregação: Vendas por Categoria

#### Estrutura de Dados (Coleção `vendas`)

```javascript
// Exemplo de documentos na coleção vendas
db.vendas.insertMany([
  {
    _id: ObjectId("..."),
    produto: "Webcam",
    categoria: "Periféricos",
    quantidade: 3,
    preco_unitario: 200.00,
    status: "concluída"
  },
  {
    _id: ObjectId("..."),
    produto: "Mouse",
    categoria: "Periféricos",
    quantidade: 15,
    preco_unitario: 50.00,
    status: "concluída"
  },
  {
    _id: ObjectId("..."),
    produto: "Monitor",
    categoria: "Monitores",
    quantidade: 2,
    preco_unitario: 800.00,
    status: "concluída"
  },
  {
    _id: ObjectId("..."),
    produto: "Teclado",
    categoria: "Periféricos",
    quantidade: 8,
    preco_unitario: 150.00,
    status: "concluída"
  },
  {
    _id: ObjectId("..."),
    produto: "SSD",
    categoria: "Armazenamento",
    quantidade: 5,
    preco_unitario: 600.00,
    status: "pendente"  // ← Este será filtrado
  }
])
```

#### Pipeline de Agregação

```javascript
db.vendas.aggregate([
  // Estágio 1: FILTRAGEM
  {
    $match: {
      status: "concluída"
    }
  },
  
  // Estágio 2: AGRUPAMENTO
  {
    $group: {
      _id: "$categoria",                    // Agrupar por categoria
      quantidade_total: { $sum: "$quantidade" },  // Somar quantidades
      numero_vendas: { $sum: 1 },          // Contar vendas
      preco_total: { $sum: { $multiply: ["$quantidade", "$preco_unitario"] } }  // Receita
    }
  },
  
  // Estágio 3: ORDENAÇÃO (opcional)
  {
    $sort: { quantidade_total: -1 }  // Ordena por maior quantidade
  }
])
```

#### Resultado Esperado:

```javascript
[
  {
    _id: "Periféricos",
    quantidade_total: 26,    // 3 + 15 + 8
    numero_vendas: 3,
    preco_total: 3050.00     // (3×200) + (15×50) + (8×150)
  },
  {
    _id: "Monitores",
    quantidade_total: 2,
    numero_vendas: 1,
    preco_total: 1600.00     // 2 × 800
  }
]
// Armazenamento foi filtrado porque status = "pendente"
```

---

### 3.2 - Variações do Pipeline

#### Pipeline Mais Complexo (Com Cálculos Adicionais)

```javascript
db.vendas.aggregate([
  {
    $match: {
      status: "concluída",
      categoria: { $exists: true }
    }
  },
  {
    $group: {
      _id: "$categoria",
      quantidade_total: { $sum: "$quantidade" },
      numero_vendas: { $sum: 1 },
      preco_total: { $sum: { $multiply: ["$quantidade", "$preco_unitario"] } },
      quantidade_media: { $avg: "$quantidade" },
      preco_maximo: { $max: "$preco_unitario" },
      preco_minimo: { $min: "$preco_unitario" }
    }
  },
  {
    $project: {
      _id: 1,
      quantidade_total: 1,
      numero_vendas: 1,
      preco_total: { $round: ["$preco_total", 2] },  // Arredondar
      quantidade_media: { $round: ["$quantidade_media", 2] },
      preco_maximo: 1,
      preco_minimo: 1,
      ticket_medio: {
        $round: [{ $divide: ["$preco_total", "$numero_vendas"] }, 2]
      }
    }
  },
  {
    $sort: { preco_total: -1 }
  }
])
```

#### Pipeline com Múltiplos Agrupamentos

```javascript
// Agrupar por categoria E produto
db.vendas.aggregate([
  {
    $match: { status: "concluída" }
  },
  {
    $group: {
      _id: {
        categoria: "$categoria",
        produto: "$produto"
      },
      quantidade: { $sum: "$quantidade" },
      receita: { $sum: { $multiply: ["$quantidade", "$preco_unitario"] } }
    }
  },
  {
    $sort: { receita: -1 }
  }
])
```

---

## Resumo dos Operadores Utilizados

| Operador | Uso | Exemplo |
|----------|-----|---------|
| `$exists` | Verificar se campo existe | `{ email: { $exists: true } }` |
| `$gte` | Maior ou igual | `{ idade: { $gte: 21 } }` |
| `$lt` | Menor que | `{ idade: { $lt: 30 } }` |
| `$match` | Filtrar documentos | `{ $match: { status: "concluída" } }` |
| `$group` | Agrupar por campo | `{ $group: { _id: "$categoria" } }` |
| `$sum` | Somar valores | `{ $sum: "$quantidade" }` |
| `$sort` | Ordenar resultados | `{ $sort: { quantidade: -1 } }` |
| `$project` | Selecionar/calcular campos | `{ $project: { nome: 1 } }` |

---

## Conclusões

✅ **Incorporação** = Melhor para dados que leem juntos (cursos + módulos)
✅ **Referência** = Melhor para dados compartilhados/reutilizáveis (instrutores em múltiplos cursos)
✅ **Consultas** = Combine `$exists`, `$gte`, `$lt` para filtros precisos
✅ **Agregação** = Use `$match` → `$group` → `$sort` para relatórios poderosos
