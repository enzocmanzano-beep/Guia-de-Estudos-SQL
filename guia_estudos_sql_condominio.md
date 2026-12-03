# Guia de Estudos — Banco de Dados / SQL
## Preparação para a prova com base na folha do condomínio

**Objetivo:** revisar SQL usando como referência a prova de Banco de Dados que apresenta o banco `condominio`, suas cinco tabelas e os registros fornecidos.

> **Importante sobre o que é provável na prova:** as fotos mostram a estrutura das tabelas e os dados do condomínio. Os relatos sobre outra turma indicam um formato com questões de múltipla escolha, interpretação de consultas SQL e uma pergunta sobre ACID. Isso ajuda a prever o estilo, mas não confirma que a sua prova terá exatamente as mesmas questões ou todos os mesmos assuntos.

---

# 1. Banco de dados usado como referência

A prova apresenta o banco:

```sql
CREATE DATABASE condominio;
USE condominio;
```

## 1.1 Tabelas e relacionamentos

- `bloco`: guarda os blocos do condomínio.
- `apartamento`: cada apartamento pertence a um bloco.
- `morador`: cada morador está associado a um apartamento.
- `salao`: guarda os salões disponíveis.
- `reserva`: registra reservas feitas por moradores para salões.

Relacionamentos identificados na estrutura:

```text
bloco 1 ---- N apartamento
apartamento 1 ---- N morador
morador 1 ---- N reserva
salao 1 ---- N reserva
```

As chaves estrangeiras são:
- `apartamento.id_bloco` → `bloco.id_bloco`
- `morador.id_apto` → `apartamento.id_apto`
- `reserva.id_morador` → `morador.id_morador`
- `reserva.id_salao` → `salao.id_salao`

## 1.2 Estrutura das tabelas conforme a folha

```sql
CREATE TABLE bloco (
    id_bloco INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(50) NOT NULL,
    qtd_apartamentos INT NOT NULL
);

CREATE TABLE apartamento (
    id_apto INT AUTO_INCREMENT PRIMARY KEY,
    id_bloco INT NOT NULL,
    numero VARCHAR(10) NOT NULL,
    valor_condominio DECIMAL(8,2) NOT NULL,
    CONSTRAINT fk_apto_bloco
        FOREIGN KEY (id_bloco) REFERENCES bloco(id_bloco)
);

CREATE TABLE morador (
    id_morador INT AUTO_INCREMENT PRIMARY KEY,
    id_apto INT NOT NULL,
    nome VARCHAR(80) NOT NULL,
    proprietario TINYINT NOT NULL,
    morador_principal TINYINT NOT NULL,
    CONSTRAINT fk_morador_apto
        FOREIGN KEY (id_apto) REFERENCES apartamento(id_apto)
);

CREATE TABLE salao (
    id_salao INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(50) NOT NULL,
    capacidade INT NOT NULL,
    valor_taxa DECIMAL(8,2) NOT NULL
);

CREATE TABLE reserva (
    id_reserva INT AUTO_INCREMENT PRIMARY KEY,
    id_morador INT NOT NULL,
    id_salao INT NOT NULL,
    data_reserva DATE NOT NULL,
    valor_pago DECIMAL(8,2) NOT NULL,
    CONSTRAINT fk_reserva_morador
        FOREIGN KEY (id_morador) REFERENCES morador(id_morador),
    CONSTRAINT fk_reserva_salao
        FOREIGN KEY (id_salao) REFERENCES salao(id_salao)
);
```

Na folha, `proprietario` e `morador_principal` usam `TINYINT`, com comentário indicando `1 = Sim` e `0 = Não`.

## 1.3 Registros mostrados na folha

### bloco

| id_bloco | descricao | qtd_apartamentos |
|---:|---|---:|
| 1 | Bloco A | 10 |
| 2 | Bloco B | 8 |
| 3 | Bloco C | 6 |

### apartamento

| id_apto | id_bloco | numero | valor_condominio |
|---:|---:|---:|---:|
| 1 | 1 | 101 | 500,00 |
| 2 | 1 | 102 | 500,00 |
| 3 | 1 | 103 | 800,00 |
| 4 | 2 | 201 | 600,00 |
| 5 | 2 | 202 | 800,00 |

### morador

| id_morador | id_apto | nome | proprietario | morador_principal |
|---:|---:|---|---:|---:|
| 1 | 1 | Carlos Silva | 1 | 1 |
| 2 | 1 | Lucas Silva | 0 | 0 |
| 3 | 2 | Ana Souza | 0 | 1 |
| 4 | 3 | Mariana Lima | 1 | 1 |
| 5 | 4 | João Pereira | 1 | 1 |
| 6 | 5 | Beatriz Costa | 0 | 1 |

### salao

| id_salao | descricao | capacidade | valor_taxa |
|---:|---|---:|---:|
| 1 | Salão Gourmet | 50 | 300,00 |
| 2 | Churrasqueira | 30 | 150,00 |
| 3 | Salão Infantil | 40 | 200,00 |

### reserva

| id_reserva | id_morador | id_salao | data_reserva | valor_pago |
|---:|---:|---:|---|---:|
| 1 | 1 | 1 | 2026-10-10 | 300,00 |
| 2 | 3 | 2 | 2026-10-15 | 150,00 |
| 3 | 1 | 2 | 2026-11-05 | 150,00 |
| 4 | 4 | 1 | 2026-11-12 | 300,00 |

**Conferência importante dos dados da foto:**
- Existem **4 reservas**: `COUNT(*) = 4`.
- Soma de `valor_pago`: **R$ 900,00**.
- Média de `valor_pago`: **R$ 225,00**.
- Maior valor pago: **R$ 300,00**.
- Menor valor pago: **R$ 150,00**.
- Morador 1 (Carlos) tem 2 reservas; morador 3 (Ana) tem 1; morador 4 (Mariana) tem 1.
- Salão 1 tem 2 reservas e total de R$ 600,00; salão 2 tem 2 reservas e total de R$ 300,00; salão 3 não tem reservas.

---

# 2. Fundamentos de SQL

## SELECT e FROM

`SELECT` escolhe o que será exibido. `FROM` indica de qual tabela os dados vêm.

```sql
SELECT nome
FROM morador;
```

Para mostrar todas as colunas:

```sql
SELECT *
FROM morador;
```

## WHERE — filtrar registros

`WHERE` filtra linhas antes de qualquer agrupamento.

```sql
SELECT *
FROM morador
WHERE proprietario = 1;
```

Mostra os moradores marcados como proprietários.

Operadores comuns:

| Operador | Significado |
|---|---|
| `=` | igual |
| `<>` ou `!=` | diferente |
| `>` | maior |
| `<` | menor |
| `>=` | maior ou igual |
| `<=` | menor ou igual |
| `AND` | as duas condições precisam ser verdadeiras |
| `OR` | pelo menos uma condição precisa ser verdadeira |
| `IN` | valor pertence a uma lista |
| `BETWEEN` | dentro de um intervalo |
| `LIKE` | procura por padrão de texto |

Exemplos:

```sql
SELECT *
FROM apartamento
WHERE valor_condominio >= 600;

SELECT *
FROM morador
WHERE proprietario = 1 AND morador_principal = 1;

SELECT *
FROM salao
WHERE id_salao IN (1, 3);

SELECT *
FROM reserva
WHERE data_reserva BETWEEN '2026-10-01' AND '2026-10-31';

SELECT *
FROM morador
WHERE nome LIKE 'A%';
```

`LIKE 'A%'` procura nomes que começam com A. `%` representa qualquer sequência de caracteres.

## ORDER BY — ordenar

```sql
SELECT *
FROM reserva
ORDER BY valor_pago DESC;
```

- `ASC`: crescente (padrão).
- `DESC`: decrescente.

## LIMIT — limitar a quantidade

```sql
SELECT *
FROM morador
LIMIT 3;
```

Retorna no máximo três linhas.

## DISTINCT — retirar repetições do resultado

```sql
SELECT DISTINCT id_morador
FROM reserva;
```

Retorna cada ID de morador uma única vez, mesmo que tenha várias reservas.

## NULL — ausência de valor

Para encontrar valores nulos:

```sql
SELECT *
FROM morador
WHERE algum_campo IS NULL;
```

Para encontrar valores preenchidos:

```sql
SELECT *
FROM morador
WHERE algum_campo IS NOT NULL;
```

Não use `= NULL`. O correto é `IS NULL` ou `IS NOT NULL`.

---

# 3. INSERT, UPDATE e DELETE

## INSERT — inserir

```sql
INSERT INTO salao (descricao, capacidade, valor_taxa)
VALUES ('Salão de Jogos', 25, 100.00);
```

Insere um novo salão. Como `id_salao` é `AUTO_INCREMENT`, ele pode ser gerado automaticamente.

## UPDATE — atualizar

```sql
UPDATE morador
SET nome = 'Carlos Silva'
WHERE id_morador = 1;
```

Altera o nome do morador de ID 1.

**Cuidado:** sem `WHERE`, o UPDATE pode alterar todas as linhas.

## DELETE — excluir

```sql
DELETE FROM reserva
WHERE id_reserva = 4;
```

Exclui a reserva de ID 4.

**Cuidado:** sem `WHERE`, o DELETE pode excluir todos os registros da tabela.

---

# 4. JOIN — combinar tabelas

JOIN combina informações relacionadas entre tabelas. A condição `ON` indica como elas se relacionam.

## INNER JOIN

Retorna somente registros que possuem correspondência nas duas tabelas.

```sql
SELECT m.nome, r.id_reserva, r.valor_pago
FROM morador m
INNER JOIN reserva r
    ON m.id_morador = r.id_morador;
```

Com os dados da folha, retorna 4 linhas, uma para cada reserva:
- Carlos Silva — reserva 1 — R$ 300,00
- Ana Souza — reserva 2 — R$ 150,00
- Carlos Silva — reserva 3 — R$ 150,00
- Mariana Lima — reserva 4 — R$ 300,00

## LEFT JOIN

Retorna todos os registros da tabela à esquerda (`morador` neste exemplo), mesmo quando não existe correspondência na tabela da direita (`reserva`). Quando não há reserva, as colunas de reserva aparecem como `NULL`.

```sql
SELECT m.nome, r.id_reserva
FROM morador m
LEFT JOIN reserva r
    ON m.id_morador = r.id_morador;
```

Com os dados da folha:
- Carlos aparece duas vezes, pois tem duas reservas.
- Ana aparece uma vez.
- Mariana aparece uma vez.
- Lucas, João e Beatriz aparecem com `id_reserva = NULL`.

O resultado tem **7 linhas**: 4 correspondências de reserva + 3 moradores sem reserva.

## RIGHT JOIN

Retorna todos os registros da tabela à direita, mesmo que não haja correspondência na tabela à esquerda.

```sql
SELECT m.nome, r.id_reserva
FROM morador m
RIGHT JOIN reserva r
    ON m.id_morador = r.id_morador;
```

Como todas as reservas da folha possuem um morador correspondente, este exemplo retorna 4 linhas.

### Resumo dos JOINs

- `INNER`: somente correspondências.
- `LEFT`: todos da tabela à esquerda + correspondências da direita.
- `RIGHT`: todos da tabela à direita + correspondências da esquerda.

---

# 5. Funções de agregação

As funções de agregação calculam informações a partir de várias linhas.

| Função | O que faz |
|---|---|
| `COUNT(*)` | conta linhas |
| `SUM(coluna)` | soma valores |
| `AVG(coluna)` | calcula média |
| `MAX(coluna)` | maior valor |
| `MIN(coluna)` | menor valor |

Aplicando à tabela `reserva` da folha:

```sql
SELECT
    COUNT(*) AS quantidade,
    SUM(valor_pago) AS total,
    AVG(valor_pago) AS media,
    MAX(valor_pago) AS maior,
    MIN(valor_pago) AS menor
FROM reserva;
```

Resultado esperado:

| quantidade | total | media | maior | menor |
|---:|---:|---:|---:|---:|
| 4 | 900,00 | 225,00 | 300,00 | 150,00 |

## GROUP BY — agrupar

`GROUP BY` reúne linhas que possuem o mesmo valor em uma coluna. É muito usado com `COUNT`, `SUM` e `AVG`.

Exemplo: total pago por salão.

```sql
SELECT id_salao, SUM(valor_pago) AS total_pago
FROM reserva
GROUP BY id_salao;
```

Resultado:

| id_salao | total_pago |
|---:|---:|
| 1 | 600,00 |
| 2 | 300,00 |

O salão 3 não aparece porque não possui nenhuma linha na tabela `reserva`. Para mostrar também salões sem reserva, seria necessário começar pela tabela `salao` e usar `LEFT JOIN`.

Exemplo: quantidade de reservas por morador.

```sql
SELECT id_morador, COUNT(*) AS total_reservas
FROM reserva
GROUP BY id_morador;
```

Resultado:

| id_morador | total_reservas |
|---:|---:|
| 1 | 2 |
| 3 | 1 |
| 4 | 1 |

## HAVING — filtrar grupos

`HAVING` filtra os grupos depois do `GROUP BY`.

Exemplo: mostrar apenas salões cujo total recebido ultrapassa R$ 200:

```sql
SELECT id_salao, SUM(valor_pago) AS total_pago
FROM reserva
GROUP BY id_salao
HAVING SUM(valor_pago) > 200;
```

Resultado: salão 1 (R$ 600,00) e salão 2 (R$ 300,00).

### WHERE x HAVING

- `WHERE`: filtra linhas antes do agrupamento.
- `HAVING`: filtra grupos depois do agrupamento.

Exemplo combinado:

```sql
SELECT id_salao, SUM(valor_pago) AS total_pago
FROM reserva
WHERE data_reserva >= '2026-11-01'
GROUP BY id_salao
HAVING SUM(valor_pago) >= 200;
```

Primeiro, `WHERE` seleciona reservas de novembro em diante. Depois, `GROUP BY` agrupa por salão. Por fim, `HAVING` mantém os grupos com soma de pelo menos R$ 200.

---

# 6. Subqueries (subconsultas)

Subquery é uma consulta dentro de outra consulta. A consulta interna fornece um resultado usado pela consulta externa.

Exemplo: encontrar moradores que possuem pelo menos uma reserva.

```sql
SELECT *
FROM morador
WHERE id_morador IN (
    SELECT id_morador
    FROM reserva
);
```

A consulta interna lista os IDs presentes em `reserva`. A consulta externa retorna os moradores cujos IDs estão nessa lista.

`IN` verifica se um valor pertence a uma lista.

Outro exemplo: salões cuja taxa é maior que a média das taxas:

```sql
SELECT *
FROM salao
WHERE valor_taxa > (
    SELECT AVG(valor_taxa)
    FROM salao
);
```

---

# 7. Chaves, tipos e restrições

## PRIMARY KEY (PK)

Identifica cada registro de forma única. Não pode haver repetição nem valor NULL.

Exemplo: `morador.id_morador`.

## FOREIGN KEY (FK)

Cria uma relação com a chave de outra tabela e garante a integridade referencial.

Exemplo:

```sql
FOREIGN KEY (id_morador)
REFERENCES morador(id_morador)
```

Significa que o `id_morador` registrado na reserva deve corresponder a um morador existente.

## Tipos e restrições da folha

| Elemento | Significado |
|---|---|
| `INT` | número inteiro |
| `TINYINT` | inteiro pequeno |
| `VARCHAR(50)` | texto com limite de caracteres |
| `DECIMAL(8,2)` | número decimal com duas casas |
| `DATE` | data |
| `NOT NULL` | exige preenchimento |
| `AUTO_INCREMENT` | gera identificadores automaticamente |
| `PRIMARY KEY` | chave primária |
| `FOREIGN KEY` | chave estrangeira |

Na tabela `morador`, a folha informa `1 = Sim` e `0 = Não` para os campos `proprietario` e `morador_principal`.

---

# 8. Transações e ACID

Uma transação agrupa operações que devem ser tratadas como uma unidade.

Comandos:

```sql
START TRANSACTION;
-- comandos SQL
COMMIT;
```

- `START TRANSACTION`: inicia.
- `COMMIT`: confirma as alterações.
- `ROLLBACK`: desfaz as alterações ainda não confirmadas.

Exemplo:

```sql
START TRANSACTION;

UPDATE apartamento
SET valor_condominio = valor_condominio + 50
WHERE id_apto = 1;

UPDATE apartamento
SET valor_condominio = valor_condominio + 50
WHERE id_apto = 2;

COMMIT;
```

Se for necessário cancelar antes do COMMIT:

```sql
ROLLBACK;
```

## ACID

| Letra | Propriedade | Significado |
|---|---|---|
| A | Atomicidade | tudo acontece ou nada acontece |
| C | Consistência | a transação respeita as regras e mantém o banco válido |
| I | Isolamento | transações simultâneas não interferem indevidamente umas nas outras |
| D | Durabilidade | alterações confirmadas permanecem salvas |

Macetes:
- Atomicidade = tudo ou nada.
- Consistência = regras respeitadas.
- Isolamento = operações simultâneas separadas.
- Durabilidade = confirmou, permanece.

---

# 9. FUNCTION, PROCEDURE e TRIGGER

Esses assuntos foram trabalhados no contexto do projeto SQL do usuário. Eles são úteis para revisar, mas **não aparecem na estrutura das duas fotos da prova do condomínio**. Portanto, devem ser tratados como revisão complementar baseada no conteúdo estudado em aula/trabalho, não como confirmação do que será cobrado.

## FUNCTION

É uma função criada no banco que retorna um valor.

Exemplo ilustrativo:

```sql
DELIMITER //

CREATE FUNCTION Dobro(p_numero INT)
RETURNS INT
DETERMINISTIC
BEGIN
    RETURN p_numero * 2;
END //

DELIMITER ;
```

Uso:

```sql
SELECT Dobro(5);
```

Retorna `10`.

## PROCEDURE

É uma rotina que pode executar comandos SQL e receber parâmetros. É chamada com `CALL`.

```sql
DELIMITER //

CREATE PROCEDURE ListarMoradores()
BEGIN
    SELECT * FROM morador;
END //

DELIMITER ;
```

Execução:

```sql
CALL ListarMoradores();
```

Parâmetros comuns:
- `IN`: recebe um valor.
- `OUT`: devolve um valor por parâmetro.
- `INOUT`: recebe e também pode devolver um valor.

## TRIGGER

É executado automaticamente quando ocorre um evento em uma tabela.

```sql
DELIMITER //

CREATE TRIGGER exemplo_morador
AFTER INSERT ON morador
FOR EACH ROW
BEGIN
    -- ação automática
END //

DELIMITER ;
```

Eventos:
- `INSERT`: inserção.
- `UPDATE`: atualização.
- `DELETE`: exclusão.

`BEFORE` executa antes do evento; `AFTER` executa depois.

Em triggers:
- `OLD`: valores anteriores.
- `NEW`: valores novos.
- Em `INSERT`, normalmente existe `NEW`.
- Em `DELETE`, normalmente existe `OLD`.
- Em `UPDATE`, podem ser usados `OLD` e `NEW`.

### Comparação rápida

| Recurso | Característica principal |
|---|---|
| FUNCTION | retorna um valor |
| PROCEDURE | executa uma rotina, chamada com `CALL` |
| TRIGGER | dispara automaticamente por um evento |

---

# 10. Como interpretar uma consulta na prova

Leia a pergunta e procure a palavra-chave:

| O enunciado pede... | Pense em... |
|---|---|
| listar / mostrar colunas | `SELECT` |
| filtrar registros | `WHERE` |
| ordenar | `ORDER BY` |
| limitar quantidade | `LIMIT` |
| eliminar repetidos | `DISTINCT` |
| combinar tabelas | `JOIN` |
| contar | `COUNT` |
| somar | `SUM` |
| média | `AVG` |
| maior / menor | `MAX` / `MIN` |
| agrupar por morador, salão ou bloco | `GROUP BY` |
| filtrar uma soma ou contagem agrupada | `HAVING` |
| verificar ausência de valor | `IS NULL` |
| consulta dentro de outra | subquery |
| iniciar / confirmar / desfazer | `START TRANSACTION` / `COMMIT` / `ROLLBACK` |

Ordem comum de escrita de uma consulta:

```sql
SELECT ...
FROM ...
JOIN ... ON ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...
LIMIT ...;
```

---

# 11. Simulado — 20 questões

As questões abaixo são exercícios autorais de treinamento, construídos com o banco do condomínio e com o estilo de múltipla escolha/interpretar SQL relatado pelo aluno. Não são questões oficiais nem previsão garantida da prova.

**Tente responder antes de consultar o gabarito.**

## Questão 1
Qual consulta lista os moradores que são proprietários (`proprietario = 1`)?

A)
```sql
SELECT * FROM morador WHERE proprietario = 1;
```

B)
```sql
SELECT * FROM morador WHERE proprietario = 0;
```

C)
```sql
SELECT proprietario FROM reserva;
```

D)
```sql
DELETE FROM morador WHERE proprietario = 1;
```

## Questão 2
Quantas linhas existem na tabela `reserva` apresentada na folha?

A) 2  
B) 3  
C) 4  
D) 6

## Questão 3
Qual é a soma dos valores de `valor_pago` nas quatro reservas?

A) R$ 600,00  
B) R$ 750,00  
C) R$ 800,00  
D) R$ 900,00

## Questão 4
Qual consulta mostra o nome do morador junto com o ID da reserva?

A)
```sql
SELECT nome, id_reserva
FROM morador, reserva;
```

B)
```sql
SELECT m.nome, r.id_reserva
FROM morador m
INNER JOIN reserva r
ON m.id_morador = r.id_morador;
```

C)
```sql
SELECT nome FROM morador WHERE id_reserva = id_morador;
```

D)
```sql
SELECT * FROM morador GROUP BY id_reserva;
```

## Questão 5
Qual JOIN permite listar todos os moradores, inclusive os que não fizeram reserva?

A) `INNER JOIN`  
B) `LEFT JOIN`, começando por `morador`  
C) `CROSS JOIN`  
D) `INNER JOIN`, começando por `reserva`

## Questão 6
Com o `LEFT JOIN` de `morador` para `reserva`, quantas linhas o resultado terá com os dados da folha?

A) 4  
B) 6  
C) 7  
D) 10

## Questão 7
Qual consulta conta quantas reservas cada morador realizou?

A)
```sql
SELECT id_morador, COUNT(*)
FROM reserva
GROUP BY id_morador;
```

B)
```sql
SELECT id_morador, COUNT(*)
FROM reserva;
```

C)
```sql
SELECT COUNT(id_morador)
FROM reserva
GROUP BY valor_pago;
```

D)
```sql
SELECT id_morador, SUM(*)
FROM reserva
GROUP BY id_morador;
```

## Questão 8
Qual consulta mostra o total pago por salão?

A)
```sql
SELECT id_salao, SUM(valor_pago)
FROM reserva
GROUP BY id_salao;
```

B)
```sql
SELECT id_salao, COUNT(*)
FROM reserva
GROUP BY valor_pago;
```

C)
```sql
SELECT SUM(valor_pago)
FROM reserva;
```

D)
```sql
SELECT id_salao, SUM(valor_pago)
FROM reserva
WHERE SUM(valor_pago) > 200;
```

## Questão 9
Qual cláusula filtra grupos depois do `GROUP BY`?

A) WHERE  
B) ORDER BY  
C) HAVING  
D) LIMIT

## Questão 10
Qual consulta mostra os salões cujo total recebido é maior que R$ 200?

A)
```sql
SELECT id_salao, SUM(valor_pago)
FROM reserva
GROUP BY id_salao
HAVING SUM(valor_pago) > 200;
```

B)
```sql
SELECT id_salao, SUM(valor_pago)
FROM reserva
WHERE SUM(valor_pago) > 200
GROUP BY id_salao;
```

C)
```sql
SELECT id_salao
FROM reserva
HAVING valor_pago > 200;
```

D)
```sql
SELECT id_salao, COUNT(*)
FROM reserva
GROUP BY id_salao
HAVING SUM(valor_pago) > 200;
```

## Questão 11
Qual comando ordena as reservas do maior para o menor valor pago?

A) `ORDER BY valor_pago ASC`  
B) `ORDER BY valor_pago DESC`  
C) `GROUP BY valor_pago DESC`  
D) `LIMIT valor_pago`

## Questão 12
Qual condição verifica corretamente um campo sem valor?

A) `campo = NULL`  
B) `campo <> NULL`  
C) `campo IS NULL`  
D) `campo LIKE NULL`

## Questão 13
O que a chave estrangeira `reserva.id_morador` garante?

A) Que cada reserva crie um morador.  
B) Que o ID do morador da reserva referencie um morador existente.  
C) Que o campo seja sempre a chave primária de reserva.  
D) Que o morador não possa fazer mais de uma reserva.

## Questão 14
O que significa `AUTO_INCREMENT`?

A) Ordena os registros automaticamente.  
B) Gera valores identificadores automaticamente.  
C) Exclui IDs repetidos.  
D) Transforma texto em número.

## Questão 15
Qual comando altera o valor do condomínio do apartamento de ID 2 para 550?

A)
```sql
UPDATE apartamento
SET valor_condominio = 550
WHERE id_apto = 2;
```

B)
```sql
INSERT INTO apartamento
SET valor_condominio = 550;
```

C)
```sql
DELETE FROM apartamento
WHERE id_apto = 2;
```

D)
```sql
SELECT valor_condominio = 550
FROM apartamento;
```

## Questão 16
Qual comando confirma as alterações de uma transação?

A) ROLLBACK  
B) SELECT  
C) COMMIT  
D) START TRANSACTION

## Questão 17
Uma operação deve ser executada por completo ou desfeita por completo. Qual propriedade ACID é essa?

A) Consistência  
B) Atomicidade  
C) Isolamento  
D) Durabilidade

## Questão 18
Depois de um COMMIT, as alterações devem permanecer salvas mesmo após uma falha. Qual propriedade ACID garante isso?

A) Atomicidade  
B) Consistência  
C) Isolamento  
D) Durabilidade

## Questão 19
Qual recurso é executado automaticamente após um evento como INSERT ou UPDATE?

A) FUNCTION  
B) PROCEDURE  
C) TRIGGER  
D) SELECT

## Questão 20
Em um trigger `AFTER UPDATE`, o que representam `OLD` e `NEW`?

A) OLD é o valor novo e NEW é o antigo.  
B) OLD é o valor anterior e NEW é o valor atualizado.  
C) Ambos representam somente o valor anterior.  
D) Ambos representam somente o valor novo.

---

# 12. Gabarito comentado

**Pare aqui se ainda não respondeu ao simulado.**

| Questão | Resposta | Explicação |
|---:|:---:|---|
| 1 | A | `WHERE proprietario = 1` filtra proprietários. |
| 2 | C | A folha apresenta quatro reservas. |
| 3 | D | 300 + 150 + 150 + 300 = 900. |
| 4 | B | O JOIN relaciona morador e reserva pela chave do morador. |
| 5 | B | LEFT JOIN preserva todos os moradores da tabela à esquerda. |
| 6 | C | Quatro linhas de reserva + três moradores sem reserva = sete linhas. |
| 7 | A | COUNT conta as reservas de cada grupo de morador. |
| 8 | A | SUM soma os pagamentos agrupados por salão. |
| 9 | C | HAVING filtra grupos. |
| 10 | A | Agrupa por salão e filtra a soma com HAVING. |
| 11 | B | DESC ordena do maior para o menor. |
| 12 | C | A verificação correta é IS NULL. |
| 13 | B | A FK exige correspondência com um morador existente. |
| 14 | B | AUTO_INCREMENT gera identificadores automaticamente. |
| 15 | A | UPDATE altera e WHERE limita ao apartamento 2. |
| 16 | C | COMMIT confirma a transação. |
| 17 | B | Atomicidade = tudo ou nada. |
| 18 | D | Durabilidade mantém as alterações confirmadas. |
| 19 | C | Trigger dispara automaticamente por evento. |
| 20 | B | OLD representa antes; NEW representa depois. |

## 13. Revisão de última hora

Antes da prova, confira se consegue explicar sem olhar:

- [ ] Diferença entre PK e FK.
- [ ] Para que servem SELECT, WHERE e ORDER BY.
- [ ] Diferença entre INNER JOIN e LEFT JOIN.
- [ ] O que COUNT, SUM, AVG, MAX e MIN fazem.
- [ ] Para que serve GROUP BY.
- [ ] Diferença entre WHERE e HAVING.
- [ ] Como funciona uma subquery com IN.
- [ ] Diferença entre INSERT, UPDATE e DELETE.
- [ ] Diferença entre COMMIT e ROLLBACK.
- [ ] O significado de cada letra de ACID.
- [ ] Diferença entre FUNCTION, PROCEDURE e TRIGGER.
- [ ] O que OLD e NEW representam em um trigger.

## 14. Estratégia para resolver questões de código

1. Leia primeiro o que o enunciado pede: listar, contar, somar, agrupar, relacionar ou alterar.
2. Identifique a tabela principal.
3. Se precisar de dados de outra tabela, procure o relacionamento e o `JOIN`.
4. Se pedir quantidade, procure `COUNT`.
5. Se pedir total, procure `SUM`.
6. Se pedir por grupo, procure `GROUP BY`.
7. Se pedir condição sobre uma soma ou contagem agrupada, procure `HAVING`.
8. Confira se a consulta está alterando dados (`INSERT`, `UPDATE`, `DELETE`) ou apenas consultando (`SELECT`).
9. Em múltipla escolha, elimine alternativas com cláusulas em ordem errada ou agregações usadas incorretamente.

**Boa revisão!** Priorize entender por que a consulta está correta, e não apenas decorar a letra do gabarito.
