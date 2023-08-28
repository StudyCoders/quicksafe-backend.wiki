**Guia de Uso dos Métodos de Interação com Banco de Dados em PHP**

Este guia tem o propósito de ensinar a utilização dos métodos de interação com bancos de dados em PHP, com foco na simplificação e organização do código. Para exemplificar, consideraremos um cenário onde a classe de conexão é referenciada como `$con` e o objetivo é interagir com uma tabela chamada `tableName`.

**1. Buscar Apenas Uma Linha**

O método `fetch` é utilizado para buscar somente uma linha com base em uma consulta SQL.

Exemplo:
```php
$linhaUnica = $con->fetch("SELECT * FROM tableName WHERE id_usuario = ?", array($id));
```

**2. Buscar Múltiplas Linhas**

O método `fetchAll` é usado para buscar várias linhas resultantes de uma consulta SQL.

Exemplo:
```php
$linhasMultiplas = $con->fetchAll("SELECT * FROM tableName ORDER BY id_usuario ASC");
```

**3. Contar Registros**

O método `count` permite contar o número de registros com base em uma consulta SQL.

Exemplo:
```php
$totalLinhas = $con->count("SELECT id_usuario FROM `USERtableName`");
```

**4. Inserir Dados**

O método `insert` insere uma nova linha ou cria uma tabela com base na consulta SQL.

Exemplo:
```php
$con->insert("INSERT INTO tableName (id_usuario) VALUES (?)", array($id));
```

**5. Atualizar Dados**

O método `update` atualiza uma linha existente na tabela.

Exemplo:
```php
$con->update("UPDATE tableName SET id_usuario = ? WHERE id_usuario = ?", array(69, $id));
```

**6. Excluir Dados**

O método `delete` exclui uma linha da tabela.

Exemplo:
```php
$con->delete("DELETE FROM tableName WHERE id_usuario = ?", array($id));
```

**7. Verificar a Existência de uma Tabela**

O método `tableExists` determina se uma tabela existe no banco de dados.

Exemplo:
```php
$tabelaExiste = $con->tableExists("tableName");
$statusTabela = ($tabelaExiste === true) ? "existe." : "NÃO existe.";
echo "Status da tabela tableName: A tabela $statusTabela";
```

Ao utilizar esses métodos, você poderá otimizar a interação com bancos de dados em PHP, tornando o código mais organizado, eficiente e fácil de manter. Lembre-se de adaptar os exemplos de acordo com sua estrutura de banco de dados e classe de conexão.