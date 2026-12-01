# Function<T, R> em Java

A interface funcional `Function<T, R>` pertence ao pacote `java.util.function` e representa uma função que recebe um argumento de um determinado tipo (`T`) e retorna um resultado de outro tipo (`R`).

É muito utilizada com Lambda Expressions, Method References e Stream API para realizar transformações de dados.

## 1. Estrutura

```java
Function<T, R> nome = parametro -> resultado;
```

- `T`: tipo do argumento recebido pela função.
- `R`: tipo do resultado retornado pela função.
- `apply()`: método abstrato responsável por executar a função.

Importação:

```java
import java.util.function.Function;
```

## 2. Exemplo básico

```java
Function<String, Integer> func = text -> text.length();

Integer result = func.apply("Java");

System.out.println(result); // 4
```

Nesse exemplo:

- `String`: tipo recebido.
- `Integer`: tipo retornado.
- `apply()`: executa a função e retorna o resultado.

## 3. Function com classes personalizadas

Podemos utilizar `Function` para trabalhar com objetos de nossas próprias classes.

Exemplo com a classe Product:

```java
Function<Product, String> func = product -> {
    return product.getName().toUpperCase();
};
```

Nesse caso:

- `Product`: objeto recebido.
- `String`: resultado retornado.
- `getName()`: recupera o nome do produto.
- `toUpperCase()`: transforma o nome em letras maiúsculas.

Utilizando a função:

```java
String result = func.apply(product);

System.out.println(result);
```

## 4. Function com Stream API e map()

Uma das aplicações mais comuns de Function é realizar transformações utilizando `map()`.

Exemplo:

```java
List<Product> products = new ArrayList<>();

products.add(new Product("celular", 122));
products.add(new Product("mouse", 250.0));
products.add(new Product("abobora", 50.0));

List<String> lista = products.stream()
        .map(p -> p.getName().toUpperCase())
        .collect(Collectors.toList());

lista.forEach(System.out::println);
```

Resultado:

```text
CELULAR
MOUSE
ABOBORA
```

O método `map()` recebe uma função e aplica essa transformação a cada elemento do Stream.

Nesse exemplo, cada objeto Product é transformado em uma String contendo seu nome em letras maiúsculas.

## 5. Function utilizando classe separada

Também podemos implementar a interface `Function` em uma classe específica.

```java
public class UpperCaseName implements Function<Product, String> {

    @Override
    public String apply(Product product) {
        return product.getName().toUpperCase();
    }
}
```

Utilização:

```java
Function<Product, String> func = new UpperCaseName();

List<String> lista = products.stream()
        .map(func)
        .collect(Collectors.toList());
```

Essa abordagem permite separar a implementação da função do código principal.

## 6. Function com Method Reference

Também podemos utilizar Method Reference para simplificar a escrita das funções.

Considerando a classe Product:

```java
public static String uppercase(Product p) {
    return p.getName().toUpperCase();
}
```

Podemos utilizar:

```java
List<String> lista = products.stream()
        .map(Product::uppercase)
        .collect(Collectors.toList());
```

Outra possibilidade é utilizar um método de instância:

```java
public String nonStaticUppercase() {
    return name.toUpperCase();
}
```

Nesse caso:

```java
List<String> lista = products.stream()
        .map(Product::nonStaticUppercase)
        .collect(Collectors.toList());
```

## 7. Métodos importantes da interface Function

| Método | Descrição |
|---|---|
| `apply()` | Executa a função e retorna o resultado. |
| `andThen()` | Executa primeiro a função atual e depois outra função. |
| `compose()` | Executa primeiro outra função e depois a função atual. |
| `identity()` | Retorna uma função que devolve o próprio argumento recebido. |

### Exemplo com andThen()

```java
Function<Integer, Integer> multiply = x -> x * 2;

Function<Integer, Integer> add = x -> x + 10;

Function<Integer, Integer> result = multiply.andThen(add);

System.out.println(result.apply(5)); // 20
```

Execução:

1. Recebe 5.
2. Multiplica por 2: resultado 10.
3. Soma 10: resultado 20.

### Exemplo com compose()

```java
Function<Integer, Integer> multiply = x -> x * 2;

Function<Integer, Integer> add = x -> x + 10;

Function<Integer, Integer> result = multiply.compose(add);

System.out.println(result.apply(5)); // 30
```

Execução:

1. Recebe 5.
2. Soma 10: resultado 15.
3. Multiplica por 2: resultado 30.

## 8. Diferença entre Function e Consumer

| Interface | Recebe argumento | Retorna resultado |
|---|---|---|
| Function<T, R> | Sim | Sim |
| Consumer<T> | Sim | Não |
| Predicate<T> | Sim | Boolean |

Exemplo:

```java
// Function: recebe Product e retorna String.
Function<Product, String> function =
        p -> p.getName().toUpperCase();

// Consumer: recebe Product e executa uma ação.
Consumer<Product> consumer =
        p -> p.setPrice(p.getPrice() * 1.1);

// Predicate: recebe Product e retorna boolean.
Predicate<Product> predicate =
        p -> p.getPrice() > 100;
```

## 9. Resumo

A interface `Function<T, R>` é utilizada quando precisamos receber um valor, processá-lo e devolver um resultado.

Sua principal aplicação é a transformação de dados, especialmente quando trabalhamos com a Stream API e o método `map()`.

**Lembre-se:**

- Function: transforma um valor e retorna outro.
- Consumer: recebe um valor e executa uma ação.
- Predicate: recebe um valor e retorna verdadeiro ou falso.
- Supplier: não recebe argumentos e fornece um resultado.
