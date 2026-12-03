# Preparação Intensiva — Prova de SQL

**Meta: 16 acertos em 20 questões (80%)**

Material complementar ao Guia de Estudos SQL — Banco de Dados.

---

# 1. Estratégia para a prova

A prova pode exigir mais do que memorizar comandos. É importante conseguir:

- Identificar o que cada comando SQL faz.
- Interpretar consultas prontas.
- Entender relacionamentos entre tabelas.
- Identificar o resultado de um `JOIN`.
- Diferenciar `WHERE` de `HAVING`.
- Entender agrupamentos e funções de agregação.
- Reconhecer transações e propriedades ACID.

**Prioridade de estudo:**

1. SELECT, WHERE e ORDER BY.
2. JOIN.
3. GROUP BY, HAVING e funções de agregação.
4. Subconsultas.
5. INSERT, UPDATE e DELETE.
6. PK, FK e relacionamentos.
7. Transações e ACID.
8. FUNCTION, PROCEDURE e TRIGGER — conteúdo complementar.

# 2. Revisão intensiva

## 2.1 SELECT e WHERE

O `SELECT` recupera informações do banco.

```sql
SELECT nome, telefone
FROM morador;
```

Retorna somente as colunas nome e telefone.

O `WHERE` filtra os registros:

```sql
SELECT *
FROM morador
WHERE id_apartamento = 2;
```

Retorna moradores vinculados ao apartamento 2.

Operadores importantes:

| Operador | Função |
|---|---|
| = | Igual |
| <> ou != | Diferente |
| > | Maior |
| < | Menor |
| >= | Maior ou igual |
| <= | Menor ou igual |
| AND | Duas condições verdadeiras |
| OR | Pelo menos uma condição verdadeira |
| LIKE | Pesquisa por padrão |
| IN | Compara com uma lista |
| BETWEEN | Intervalo de valores |

Exemplo:

```sql
SELECT *
FROM morador
WHERE nome LIKE 'A%';
```

Encontra nomes que começam com A.

## 2.2 ORDER BY, LIMIT e DISTINCT

```sql
SELECT *
FROM morador
ORDER BY nome ASC;
```

Ordena alfabeticamente.

- `ASC`: crescente.
- `DESC`: decrescente.

```sql
SELECT *
FROM morador
LIMIT 5;
```

Retorna no máximo cinco registros.

```sql
SELECT DISTINCT id_apartamento
FROM morador;
```

Retorna os apartamentos sem repetir valores.

## 2.3 INSERT, UPDATE e DELETE

**INSERT:** adiciona registros.

```sql
INSERT INTO morador (nome, id_apartamento)
VALUES ('Carlos', 3);
```

**UPDATE:** altera registros existentes.

```sql
UPDATE morador
SET nome = 'Carlos Silva'
WHERE id_morador = 1;
```

**DELETE:** exclui registros.

```sql
DELETE FROM morador
WHERE id_morador = 1;
```

Atenção: sem `WHERE`, UPDATE e DELETE podem afetar todos os registros da tabela.

## 2.4 JOIN

O JOIN combina informações de tabelas relacionadas.

Imagine:

**Tabela morador**

| id_morador | nome | id_apartamento |
|---|---|---|
| 1 | Ana | 10 |
| 2 | João | 20 |
| 3 | Pedro | 10 |

**Tabela apartamento**

| id_apartamento | numero |
|---|---|
| 10 | 101 |
| 20 | 202 |

Consulta:

```sql
SELECT m.nome, a.numero
FROM morador m
INNER JOIN apartamento a
ON m.id_apartamento = a.id_apartamento;
```

Resultado:

| nome | numero |
|---|---|
| Ana | 101 |
| João | 202 |
| Pedro | 101 |

**Diferenças importantes:**

- `INNER JOIN`: somente correspondências entre as tabelas.
- `LEFT JOIN`: todos os registros da tabela à esquerda, mesmo sem correspondência à direita.
- `RIGHT JOIN`: todos os registros da tabela à direita, mesmo sem correspondência à esquerda.

## 2.5 Funções de agregação

| Função | O que faz |
|---|---|
| COUNT() | Conta registros |
| SUM() | Soma valores |
| AVG() | Calcula média |
| MAX() | Retorna o maior valor |
| MIN() | Retorna o menor valor |

Exemplo:

```sql
SELECT COUNT(*)
FROM morador;
```

Conta quantos registros existem na tabela.

## 2.6 GROUP BY e HAVING

O `GROUP BY` agrupa registros que possuem valores iguais em determinada coluna.

```sql
SELECT id_apartamento, COUNT(*) AS total
FROM morador
GROUP BY id_apartamento;
```

Mostra a quantidade de moradores por apartamento.

O `HAVING` filtra os grupos:

```sql
SELECT id_apartamento, COUNT(*) AS total
FROM morador
GROUP BY id_apartamento
HAVING COUNT(*) > 1;
```

Mostra somente apartamentos com mais de um morador.

**Não confunda:**

- WHERE: filtra registros antes do agrupamento.
- HAVING: filtra grupos depois do agrupamento.

## 2.7 Subconsultas

Uma subconsulta é uma consulta dentro de outra consulta.

```sql
SELECT nome
FROM morador
WHERE id_apartamento IN (
    SELECT id_apartamento
    FROM apartamento
    WHERE numero = 101
);
```

Primeiro, a consulta interna encontra o apartamento 101.

Depois, a consulta externa encontra os moradores vinculados a ele.

Uma dica: leia primeiro a consulta interna e depois a externa.

## 2.8 Chaves e relacionamentos

- PK: chave primária. Identifica exclusivamente cada registro.
- FK: chave estrangeira. Faz referência à chave de outra tabela.

Relacionamentos:

- 1:1 — um registro se relaciona com outro.
- 1:N — um registro pode se relacionar com vários.
- N:N — vários registros podem se relacionar com vários; normalmente utiliza uma tabela associativa.

## 2.9 Transações e ACID

Uma transação agrupa operações que devem ser tratadas como uma unidade.

```sql
START TRANSACTION;

UPDATE apartamento
SET numero = 105
WHERE id_apartamento = 10;

COMMIT;
```

- `COMMIT`: confirma as alterações.
- `ROLLBACK`: desfaz alterações ainda não confirmadas.

**ACID:**

| Propriedade | Significado |
|---|---|
| Atomicidade | Tudo acontece ou nada acontece |
| Consistência | Mantém as regras do banco |
| Isolamento | Evita interferências indevidas entre transações |
| Durabilidade | Garante a persistência após confirmação |

## 2.10 FUNCTION, PROCEDURE e TRIGGER

Conteúdo complementar de revisão:

- FUNCTION: rotina que retorna um valor.
- PROCEDURE: rotina armazenada executada por chamada.
- TRIGGER: rotina executada automaticamente após ou antes de determinados eventos.
- OLD: representa os valores anteriores em eventos compatíveis.
- NEW: representa os novos valores em eventos compatíveis.

A sintaxe depende do SGBD utilizado.

---

# 3. Treinamento de interpretação de código

Antes dos simulados, tente responder mentalmente:

**Exemplo 1**

```sql
SELECT COUNT(*)
FROM morador
WHERE id_apartamento = 10;
```

O que retorna?

Resposta: a quantidade de moradores vinculados ao apartamento 10.

**Exemplo 2**

```sql
SELECT id_apartamento, COUNT(*)
FROM morador
GROUP BY id_apartamento
HAVING COUNT(*) >= 2;
```

O que retorna?

Resposta: os apartamentos que possuem pelo menos dois moradores e a quantidade de moradores de cada um.

**Exemplo 3**

```sql
SELECT m.nome, a.numero
FROM morador m
LEFT JOIN apartamento a
ON m.id_apartamento = a.id_apartamento;
```

O que acontece se um morador não possuir apartamento correspondente?

Resposta: ele continua aparecendo no resultado, mas as colunas de apartamento ficam NULL.

---

# 4. Simulado 1 — Conhecimentos gerais de SQL

**20 questões — 1 ponto por questão.**

### Questão 1

Qual comando é utilizado para consultar informações de uma tabela?

A) INSERT  
B) SELECT  
C) UPDATE  
D) DELETE

### Questão 2

Qual cláusula filtra registros antes do agrupamento?

A) HAVING  
B) GROUP BY  
C) WHERE  
D) ORDER BY

### Questão 3

Qual JOIN retorna apenas os registros que possuem correspondência nas duas tabelas?

A) LEFT JOIN  
B) RIGHT JOIN  
C) INNER JOIN  
D) FULL JOIN

### Questão 4

Qual função calcula a média dos valores?

A) SUM()  
B) COUNT()  
C) MAX()  
D) AVG()

### Questão 5

Qual comando confirma uma transação?

A) ROLLBACK  
B) COMMIT  
C) DELETE  
D) DROP

### Questão 6

Qual propriedade ACID garante que uma transação seja executada por completo ou não seja executada?

A) Durabilidade  
B) Isolamento  
C) Atomicidade  
D) Consistência

### Questão 7

Qual comando adiciona um novo registro?

A) INSERT  
B) UPDATE  
C) SELECT  
D) ALTER

### Questão 8

Qual é a função da chave estrangeira?

A) Ordenar registros  
B) Identificar exclusivamente uma tabela  
C) Relacionar tabelas  
D) Excluir duplicações

### Questão 9

Qual cláusula organiza os resultados?

A) WHERE  
B) ORDER BY  
C) HAVING  
D) FROM

### Questão 10

Qual comando remove registros de uma tabela?

A) DROP  
B) UPDATE  
C) DELETE  
D) SELECT

### Questão 11

Qual função retorna a quantidade de registros?

A) AVG()  
B) SUM()  
C) COUNT()  
D) MIN()

### Questão 12

Qual cláusula é utilizada para agrupar registros?

A) GROUP BY  
B) ORDER BY  
C) WHERE  
D) LIMIT

### Questão 13

Qual comando desfaz alterações ainda não confirmadas em uma transação?

A) COMMIT  
B) ROLLBACK  
C) UPDATE  
D) INSERT

### Questão 14

O que o DISTINCT faz?

A) Ordena os registros  
B) Exclui a tabela  
C) Evita valores duplicados no resultado  
D) Soma os valores

### Questão 15

Qual expressão verifica se um campo possui valor nulo?

A) = NULL  
B) IS NULL  
C) == NULL  
D) LIKE NULL

### Questão 16

Qual alternativa representa uma relação de muitos para muitos?

A) 1:1  
B) 1:N  
C) N:N  
D) 1:0

### Questão 17

Qual propriedade ACID está relacionada à persistência dos dados após o COMMIT?

A) Atomicidade  
B) Durabilidade  
C) Isolamento  
D) Consistência

### Questão 18

Qual objeto executa automaticamente uma rotina em resposta a eventos na tabela?

A) FUNCTION  
B) PROCEDURE  
C) TRIGGER  
D) SELECT

### Questão 19

Qual é a função do HAVING?

A) Filtrar grupos  
B) Inserir registros  
C) Criar tabelas  
D) Ordenar colunas

### Questão 20

O que acontece quando utilizamos UPDATE sem WHERE?

A) Nada acontece  
B) Apenas o primeiro registro é alterado  
C) Todos os registros podem ser alterados  
D) A tabela é excluída

---

# 5. Simulado 2 — Interpretação de consultas SQL

Considere as tabelas abaixo.

**morador**

| id_morador | nome | id_apartamento |
|---|---|---|
| 1 | Ana | 10 |
| 2 | João | 20 |
| 3 | Pedro | 10 |
| 4 | Maria | 30 |
| 5 | Lucas | 20 |

**apartamento**

| id_apartamento | numero |
|---|---|
| 10 | 101 |
| 20 | 202 |
| 30 | 303 |

### Questão 1

```sql
SELECT *
FROM morador
WHERE id_apartamento = 10;
```

Quantos registros serão retornados?

A) 1  
B) 2  
C) 3  
D) 5

### Questão 2

```sql
SELECT nome
FROM morador
ORDER BY nome DESC;
```

Qual será a primeira pessoa apresentada?

A) Ana  
B) João  
C) Lucas  
D) Pedro

### Questão 3

```sql
SELECT COUNT(*)
FROM morador;
```

Qual será o resultado?

A) 3  
B) 4  
C) 5  
D) 10

### Questão 4

```sql
SELECT id_apartamento, COUNT(*)
FROM morador
GROUP BY id_apartamento;
```

Quantos grupos serão formados?

A) 2  
B) 3  
C) 4  
D) 5

### Questão 5

```sql
SELECT id_apartamento, COUNT(*)
FROM morador
GROUP BY id_apartamento
HAVING COUNT(*) > 1;
```

Quais apartamentos aparecerão?

A) Somente 10  
B) Somente 20  
C) 10 e 20  
D) 10, 20 e 30

### Questão 6

```sql
SELECT m.nome, a.numero
FROM morador m
INNER JOIN apartamento a
ON m.id_apartamento = a.id_apartamento;
```

Quantas linhas serão retornadas?

A) 2  
B) 3  
C) 4  
D) 5

### Questão 7

```sql
SELECT DISTINCT id_apartamento
FROM morador;
```

Quantos valores diferentes serão apresentados?

A) 2  
B) 3  
C) 4  
D) 5

### Questão 8

```sql
SELECT *
FROM morador
LIMIT 2;
```

Quantos registros serão apresentados?

A) 1  
B) 2  
C) 3  
D) 5

### Questão 9

```sql
SELECT nome
FROM morador
WHERE nome LIKE 'M%';
```

Qual nome será retornado?

A) Ana  
B) João  
C) Maria  
D) Lucas

### Questão 10

```sql
SELECT MAX(id_apartamento)
FROM morador;
```

Qual será o resultado?

A) 10  
B) 20  
C) 30  
D) 5

### Questão 11

```sql
SELECT AVG(id_apartamento)
FROM morador;
```

Qual será o resultado?

A) 10  
B) 18  
C) 20  
D) 30

### Questão 12

```sql
SELECT nome
FROM morador
WHERE id_apartamento IN (10, 30);
```

Quantos nomes serão retornados?

A) 1  
B) 2  
C) 3  
D) 5

### Questão 13

```sql
SELECT m.nome, a.numero
FROM morador m
LEFT JOIN apartamento a
ON m.id_apartamento = a.id_apartamento;
```

Qual afirmação está correta?

A) Somente moradores do apartamento 10 aparecem.  
B) Todos os moradores aparecem, inclusive os sem correspondência.  
C) Somente apartamentos aparecem.  
D) A consulta exclui os moradores.

### Questão 14

```sql
SELECT id_apartamento, COUNT(*)
FROM morador
WHERE id_apartamento = 20
GROUP BY id_apartamento;
```

Qual será a quantidade retornada?

A) 1  
B) 2  
C) 3  
D) 5

### Questão 15

```sql
UPDATE morador
SET nome = 'João Silva'
WHERE id_morador = 2;
```

O que acontece?

A) Um novo morador é criado.  
B) O morador de ID 2 tem seu nome alterado.  
C) Todos os moradores são excluídos.  
D) O apartamento 20 é excluído.

### Questão 16

```sql
DELETE FROM morador
WHERE id_morador = 4;
```

Qual registro será excluído?

A) Ana  
B) João  
C) Pedro  
D) Maria

### Questão 17

```sql
SELECT nome
FROM morador
WHERE id_apartamento = (
    SELECT id_apartamento
    FROM apartamento
    WHERE numero = 303
);
```

Qual nome será retornado?

A) Ana  
B) João  
C) Maria  
D) Lucas

### Questão 18

Qual é o objetivo do `GROUP BY`?

A) Excluir registros repetidos permanentemente.  
B) Agrupar registros com valores iguais.  
C) Ordenar os registros.  
D) Criar uma nova tabela.

### Questão 19

Qual propriedade ACID garante que transações concorrentes não interfiram indevidamente umas nas outras?

A) Atomicidade  
B) Consistência  
C) Isolamento  
D) Durabilidade

### Questão 20

Qual é a diferença entre WHERE e HAVING?

A) São exatamente iguais.  
B) WHERE filtra registros e HAVING filtra grupos.  
C) WHERE ordena e HAVING exclui.  
D) HAVING cria tabelas.

---

# 6. Gabarito comentado

**Atenção:** tente responder aos simulados antes de consultar esta seção.

## Simulado 1

| Questão | Resposta | Explicação |
|---|---|---|
| 1 | B | SELECT consulta dados. |
| 2 | C | WHERE filtra registros. |
| 3 | C | INNER JOIN retorna correspondências. |
| 4 | D | AVG calcula média. |
| 5 | B | COMMIT confirma a transação. |
| 6 | C | Atomicidade garante tudo ou nada. |
| 7 | A | INSERT adiciona registros. |
| 8 | C | FK estabelece relacionamentos. |
| 9 | B | ORDER BY ordena resultados. |
| 10 | C | DELETE exclui registros. |
| 11 | C | COUNT conta registros. |
| 12 | A | GROUP BY agrupa. |
| 13 | B | ROLLBACK desfaz alterações não confirmadas. |
| 14 | C | DISTINCT elimina duplicações do resultado. |
| 15 | B | IS NULL verifica valores nulos. |
| 16 | C | N:N representa muitos para muitos. |
| 17 | B | Durabilidade garante persistência. |
| 18 | C | TRIGGER executa automaticamente. |
| 19 | A | HAVING filtra grupos. |
| 20 | C | Sem WHERE, todos os registros podem ser afetados. |

## Simulado 2

| Questão | Resposta | Explicação |
|---|---|---|
| 1 | B | Ana e Pedro estão no apartamento 10. |
| 2 | B | João é o último alfabeticamente e vem primeiro na ordem DESC. |
| 3 | C | Existem cinco moradores. |
| 4 | B | Existem três apartamentos diferentes. |
| 5 | C | Apartamentos 10 e 20 têm dois moradores cada. |
| 6 | D | Todos os cinco possuem correspondência. |
| 7 | B | Existem três IDs diferentes. |
| 8 | B | LIMIT 2 retorna até duas linhas. |
| 9 | C | Maria começa com M. |
| 10 | C | O maior ID é 30. |
| 11 | B | (10 + 20 + 10 + 30 + 20) / 5 = 18. |
| 12 | C | Ana, Pedro e Maria. |
| 13 | B | LEFT JOIN preserva todos os moradores. |
| 14 | B | João e Lucas estão no apartamento 20. |
| 15 | B | UPDATE altera o registro de ID 2. |
| 16 | D | Maria possui ID 4. |
| 17 | C | O apartamento 303 corresponde ao ID 30, de Maria. |
| 18 | B | GROUP BY agrupa valores iguais. |
| 19 | C | Isolamento trata da execução concorrente. |
| 20 | B | WHERE filtra linhas; HAVING filtra grupos. |

---

# 7. Controle de desempenho

A meta é alcançar pelo menos 16 acertos em cada simulado.

| Acertos | Desempenho |
|---|---|
| 0–9 | Precisa reforçar a base |
| 10–12 | Está evoluindo, mas precisa revisar |
| 13–15 | Está próximo da meta |
| 16–17 | Meta alcançada |
| 18–20 | Excelente desempenho |

**Minha recomendação:** não basta acertar por sorte. Explique por que a alternativa correta está certa e por que as outras estão erradas.

---

# 8. Revisão final antes da prova

- [ ] Sei diferenciar SELECT, INSERT, UPDATE e DELETE.
- [ ] Sei utilizar WHERE e ORDER BY.
- [ ] Sei diferenciar INNER JOIN e LEFT JOIN.
- [ ] Sei utilizar COUNT, SUM, AVG, MAX e MIN.
- [ ] Sei explicar GROUP BY e HAVING.
- [ ] Consigo interpretar subconsultas.
- [ ] Sei diferenciar PK e FK.
- [ ] Sei explicar COMMIT e ROLLBACK.
- [ ] Sei explicar as quatro propriedades ACID.
- [ ] Consigo interpretar consultas SQL sem depender de decorar respostas.
- [ ] Acertei pelo menos 16 questões nos simulados.

**Objetivo final: chegar à prova sabendo interpretar, não apenas memorizar.**

Boa prova!
