
# PreparedStatement (JDBC)

## 1. O que é PreparedStatement?

O `PreparedStatement` é uma interface do JDBC utilizada para executar comandos SQL parametrizados no banco de dados.

Diferentemente do `Statement`, permite utilizar parâmetros representados pelo caractere `?`, que são preenchidos posteriormente por meio de métodos específicos.

### Principais vantagens

- **Segurança:** ajuda a prevenir SQL Injection.
- **Organização:** separa o comando SQL dos valores utilizados.
- **Reutilização:** permite executar o mesmo comando SQL com diferentes parâmetros.
- **Tipagem:** disponibiliza métodos específicos para cada tipo de dado.

## 2. Criando um PreparedStatement

Para criar um `PreparedStatement`, utilizamos o método `prepareStatement()` da conexão JDBC.

```java
PreparedStatement ps = con.prepareStatement(
    "INSERT INTO seller "
    + "(Name, Email, BirthDate, BaseSalary, DepartmentId) "
    + "VALUES (?, ?, ?, ?, ?)"
);prepareStatement
```

Os pontos de interrogação (`?`) representam os parâmetros que serão preenchidos posteriormente.

## 3. Preenchendo os parâmetros

O JDBC disponibiliza métodos para definir os valores de cada parâmetro.

Exemplo:

```java
ps.setString(1, "Charles");
ps.setString(2, "charles@gmail.com");
ps.setDate(3, sqlDate);
ps.setDouble(4, 3000.0);
ps.setInt(5, 1);
```

### Principais métodos

| Método           | Tipo de dado       |
| ---------------- | ------------------ |
| `setString()`    | String             |
| `setInt()`       | int                |
| `setDouble()`    | double             |
| `setFloat()`     | float              |
| `setBoolean()`   | boolean            |
| `setDate()`      | java.sql.Date      |
| `setTimestamp()` | java.sql.Timestamp |
| `setLong()`      | long               |
| `setNull()`      | Valores nulos      |

**Importante:** os parâmetros começam na posição 1, e não na posição 0.

## 4. Executando comandos SQL

Existem três métodos importantes:

### executeUpdate()

Utilizado para comandos que modificam os dados do banco.

Exemplos:

- INSERT
- UPDATE
- DELETE

Retorna um `int` indicando a quantidade de linhas afetadas.

```java
int rowsAffected = ps.executeUpdate();

System.out.println("Linhas afetadas: " + rowsAffected);
```

### executeQuery()

Utilizado para executar consultas SELECT.

Retorna um objeto `ResultSet`, que permite percorrer os registros retornados.

```java
ResultSet rs = ps.executeQuery();

while (rs.next()) {
    System.out.println(rs.getString("Name"));
}
```

### execute()

Método mais genérico, utilizado quando não sabemos previamente se o comando retornará um `ResultSet`.

Retorna um boolean:

- `true`: o resultado é um ResultSet.
- `false`: o resultado é uma quantidade de linhas afetadas ou nenhum resultado.

## 5. Recuperando chaves geradas (Generated Keys)

Quando inserimos um registro com uma chave primária gerada automaticamente (AUTO_INCREMENT), podemos recuperar o ID criado pelo banco.

Para isso, utilizamos:

```java
PreparedStatement ps = con.prepareStatement(
    "INSERT INTO seller (Name, Email) VALUES (?, ?)",
    Statement.RETURN_GENERATED_KEYS
);
```

Após executar o INSERT:

```java
int rowsAffected = ps.executeUpdate();

if (rowsAffected > 0) {

    ResultSet rs = ps.getGeneratedKeys();

    while (rs.next()) {
        System.out.println("ID gerado: " + rs.getInt(1));
    }
}
```

O método `getGeneratedKeys()` retorna um `ResultSet` contendo as chaves geradas pelo banco.

## 6. Diferença entre Statement e PreparedStatement

| Statement                                           | PreparedStatement                   |
| --------------------------------------------------- | ----------------------------------- |
| Executa SQL diretamente                             | Executa SQL parametrizado           |
| Não utiliza parâmetros `?`                          | Utiliza parâmetros `?`              |
| Maior risco de SQL Injection quando há concatenação | Ajuda a prevenir SQL Injection      |
| Menos conveniente para SQL repetitivo               | Facilita a reutilização de comandos |

## 7. Boas práticas

- Prefira `PreparedStatement` para executar comandos SQL com parâmetros.
- Evite concatenar valores diretamente na instrução SQL.
- Utilize `executeUpdate()` para INSERT, UPDATE e DELETE.
- Utilize `executeQuery()` para SELECT.
- Feche os recursos utilizados, como `PreparedStatement` e `ResultSet`.
- Prefira `try-with-resources` para gerenciar recursos JDBC.

### Exemplo completo

```java
try (Connection con = DB.getConnect();
     PreparedStatement ps = con.prepareStatement(
         "INSERT INTO seller "
         + "(Name, Email, BirthDate, BaseSalary, DepartmentId) "
         + "VALUES (?, ?, ?, ?, ?)",
         Statement.RETURN_GENERATED_KEYS
     )) {

    ps.setString(1, "Charles");
    ps.setString(2, "charles@gmail.com");
    ps.setDate(3, java.sql.Date.valueOf("2026-12-01"));
    ps.setDouble(4, 3000.0);
    ps.setInt(5, 1);

    int rowsAffected = ps.executeUpdate();

    if (rowsAffected > 0) {
        try (ResultSet rs = ps.getGeneratedKeys()) {
            if (rs.next()) {
                System.out.println("ID gerado: " + rs.getInt(1));
            }
        }
    }

} catch (SQLException e) {
    e.printStackTrace();
}
```

---

## Resumo

O `PreparedStatement` permite executar comandos SQL parametrizados através do JDBC.

Seu funcionamento básico consiste em:

1. Criar a conexão com o banco.
2. Preparar o comando SQL com `?`.
3. Definir os valores utilizando `setString()`, `setInt()`, `setDouble()` etc.
4. Executar o comando com `executeUpdate()` ou `executeQuery()`.
5. Recuperar os resultados, quando necessário.
6. Fechar os recursos utilizados.
