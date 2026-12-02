# Manual: Configuração de conexão MySQL com JDBC e Maven

## 1. Objetivo

Este manual explica como organizar as configurações de acesso ao MySQL
em um projeto Java com Maven e como criar uma classe `DB` para:

-   Carregar as configurações do arquivo `db.properties`;
-   Abrir uma conexão com o MySQL;
-   Fechar a conexão;
-   Fechar objetos `Statement` e `ResultSet`.

A ideia é separar as configurações do banco de dados do código Java.

> **Segurança:** não coloque senhas reais em repositórios públicos. O
> arquivo `db.properties` deve ser ignorado pelo Git. Se uma senha real
> já foi publicada, altere-a no MySQL.

------------------------------------------------------------------------

## 2. Estrutura do projeto Maven

O arquivo `db.properties` deve ficar em `src/main/resources`, pois essa
pasta é destinada aos recursos da aplicação.

``` text
MeuProjeto/
├── src/
│   └── main/
│       ├── java/
│       │   ├── db/
│       │   │   └── DB.java
│       │   └── Main.java
│       └── resources/
│           └── db.properties
├── .gitignore
└── pom.xml
```

O Maven copia o conteúdo de `src/main/resources` para o classpath
durante a compilação. Por isso, podemos carregar o arquivo pelo
`ClassLoader`, sem informar o caminho físico completo.

------------------------------------------------------------------------

## 3. Criar o arquivo `db.properties`

Dentro de `src/main/resources`, crie o arquivo `db.properties`.

Exemplo:

``` properties
user=seu_usuario
password=sua_senha
dburl=jdbc:mysql://localhost:3306/javatest?allowPublicKeyRetrieval=true&useSSL=false
```

### Significado das propriedades

  -----------------------------------------------------------------------
  Propriedade                         Finalidade
  ----------------------------------- -----------------------------------
  `user`                              Usuário utilizado para autenticar
                                      no MySQL.

  `password`                          Senha do usuário do MySQL.

  `dburl`                             URL JDBC com endereço, porta, banco
                                      e parâmetros da conexão.
  -----------------------------------------------------------------------

Na URL:

-   `localhost`: servidor MySQL na própria máquina;
-   `3306`: porta do MySQL (confirme a porta configurada no seu
    ambiente);
-   `javatest`: nome do banco de dados;
-   `allowPublicKeyRetrieval=true`: permite a recuperação da chave
    pública para o fluxo de autenticação do MySQL;
-   `useSSL=false`: desativa SSL. É uma configuração comum em ambiente
    local de estudo; em produção, configure TLS adequadamente.

**Observação:** não é necessário declarar `useSSL=false` duas vezes.
Como o parâmetro já está na URL, ele foi omitido como propriedade
separada neste exemplo.

------------------------------------------------------------------------

## 4. Criar a classe `DB`

Crie a classe `DB.java` no pacote `db`.

Ela será responsável por centralizar a conexão e o fechamento dos
recursos JDBC.

### Código completo

``` java
package db;

import java.io.IOException;
import java.io.InputStream;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Properties;

public class DB {

    private static Connection connection = null;

    // Abre e retorna a conexão com o banco de dados.
    public static Connection getConnection() {

        if (connection == null) {
            try {
                Properties properties = loadProperties();

                String url = properties.getProperty("dburl");
                String user = properties.getProperty("user");
                String password = properties.getProperty("password");

                connection = DriverManager.getConnection(url, user, password);

            } catch (SQLException e) {
                throw new RuntimeException("Erro ao conectar ao banco de dados.", e);
            }
        }

        return connection;
    }

    // Fecha a conexão com o banco de dados.
    public static void closeConnection() {

        if (connection != null) {
            try {
                connection.close();
            } catch (SQLException e) {
                throw new RuntimeException("Erro ao fechar a conexão.", e);
            } finally {
                connection = null;
            }
        }
    }

    // Fecha um Statement.
    public static void closeStatement(Statement statement) {

        if (statement != null) {
            try {
                statement.close();
            } catch (SQLException e) {
                throw new RuntimeException("Erro ao fechar o Statement.", e);
            }
        }
    }

    // Fecha um ResultSet.
    public static void closeResultSet(ResultSet resultSet) {

        if (resultSet != null) {
            try {
                resultSet.close();
            } catch (SQLException e) {
                throw new RuntimeException("Erro ao fechar o ResultSet.", e);
            }
        }
    }

    // Carrega as configurações do arquivo db.properties.
    private static Properties loadProperties() {

        try (InputStream input = DB.class
                .getClassLoader()
                .getResourceAsStream("db.properties")) {

            if (input == null) {
                throw new RuntimeException(
                        "Arquivo db.properties não encontrado em src/main/resources."
                );
            }

            Properties properties = new Properties();
            properties.load(input);

            return properties;

        } catch (IOException e) {
            throw new RuntimeException("Erro ao carregar db.properties.", e);
        }
    }
}
```

------------------------------------------------------------------------

## 5. Entendendo os métodos

### `getConnection()`

Responsável por estabelecer a conexão com o MySQL.

1.  Verifica se a variável `connection` está nula;
2.  Carrega as propriedades do arquivo;
3.  Recupera URL, usuário e senha;
4.  Utiliza `DriverManager.getConnection()` para abrir a conexão;
5.  Retorna o objeto `Connection`.

A variável foi declarada como `static` para que a classe mantenha uma
referência compartilhada à conexão.

### `closeConnection()`

Fecha a conexão com o banco de dados quando ela não for mais necessária.

Depois do fechamento, a variável recebe `null`, permitindo que uma
próxima chamada a `getConnection()` estabeleça uma nova conexão.

### `closeStatement(Statement statement)`

Fecha o objeto `Statement`, utilizado para executar comandos SQL.

### `closeResultSet(ResultSet resultSet)`

Fecha o `ResultSet`, utilizado para percorrer os registros retornados
por uma consulta.

### `loadProperties()`

Carrega o arquivo `db.properties`.

A instrução:

``` java
DB.class.getClassLoader().getResourceAsStream("db.properties")
```

procura o arquivo no classpath da aplicação.

O `InputStream` é fechado automaticamente pelo `try-with-resources`.

------------------------------------------------------------------------

## 6. Utilizando a classe `DB` no Main

Exemplo de consulta para listar os departamentos:

``` java
import db.DB;

import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class Main {

    public static void main(String[] args) {

        Connection connection = null;
        Statement statement = null;
        ResultSet resultSet = null;

        try {
            connection = DB.getConnection();

            statement = connection.createStatement();

            resultSet = statement.executeQuery(
                    "SELECT * FROM department"
            );

            while (resultSet.next()) {
                System.out.println(
                        resultSet.getInt("Id") + " " +
                        resultSet.getString("Name")
                );
            }

        } catch (SQLException e) {
            throw new RuntimeException("Erro ao executar consulta.", e);

        } finally {
            DB.closeResultSet(resultSet);
            DB.closeStatement(statement);
            DB.closeConnection();
        }
    }
}
```

Ajuste `department`, `Id` e `Name` para os nomes reais da sua tabela e
colunas.

A ordem de fechamento é importante: primeiro o `ResultSet`, depois o
`Statement` e, por último, a `Connection`.

> Em código novo, prefira `try-with-resources` para fechar
> automaticamente os recursos JDBC. Os métodos de fechamento acima
> ajudam a compreender e organizar o gerenciamento manual dos recursos.

------------------------------------------------------------------------

## 7. Diferença entre `Statement` e `PreparedStatement`

Neste primeiro exemplo foi utilizado:

``` java
Statement statement = connection.createStatement();
```

O `Statement` executa uma instrução SQL diretamente.

Mais adiante, estude `PreparedStatement`, que permite utilizar
parâmetros:

``` java
String sql = "SELECT * FROM department WHERE Id = ?";

PreparedStatement statement = connection.prepareStatement(sql);
statement.setInt(1, 1);

ResultSet resultSet = statement.executeQuery();
```

O `?` é um parâmetro preenchido pelo método `setInt()`. Para valores
recebidos de usuários, prefira `PreparedStatement`, pois ele ajuda a
prevenir SQL Injection.

------------------------------------------------------------------------

## 8. Cuidados com o Git

Como o arquivo contém credenciais, adicione ao `.gitignore`:

``` gitignore
src/main/resources/db.properties
```

Se precisar compartilhar o projeto, disponibilize um arquivo de exemplo
sem credenciais reais, como `db.properties.example`:

``` properties
user=seu_usuario
password=sua_senha
dburl=jdbc:mysql://localhost:3306/nome_do_banco?allowPublicKeyRetrieval=true&useSSL=false
```

Cada pessoa pode copiar esse arquivo para `db.properties` e preencher
suas próprias configurações.

------------------------------------------------------------------------

## 9. Resumo

  Elemento          Responsabilidade
  ----------------- -------------------------------------------
  `db.properties`   Armazenar as configurações de conexão.
  `Properties`      Ler e acessar as propriedades do arquivo.
  `InputStream`     Ler o arquivo a partir do classpath.
  `DriverManager`   Criar a conexão JDBC.
  `Connection`      Representar a conexão com o banco.
  `Statement`       Executar comandos SQL.
  `ResultSet`       Percorrer os resultados de uma consulta.
  `SQLException`    Representar erros relacionados ao JDBC.

**Fluxo geral:**

``` text
Main
  |
  v
DB.getConnection()
  |
  v
loadProperties()
  |
  v
db.properties
  |
  v
DriverManager.getConnection()
  |
  v
MySQL
```

Este padrão é uma introdução à organização da camada de acesso a dados
com JDBC. Em aplicações maiores, é importante evoluir para gerenciamento
de conexões com pool, como HikariCP, e utilizar `PreparedStatement` ou
uma camada de persistência apropriada.
