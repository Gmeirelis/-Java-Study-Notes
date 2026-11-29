# Predicate – Java

## 1. O que é Predicate?

`Predicate` é uma interface funcional e genérica do Java utilizada para avaliar uma condição sobre determinado objeto, retornando um valor booleano (`true` ou `false`).

É muito utilizada para realizar filtros, validações e remoção de elementos de coleções.

Importação:

```java
import java.util.function.Predicate;
```

## 2. Como funciona?

A interface Predicate possui um método abstrato chamado `test()`.

Sua estrutura é:

```java
public interface Predicate<T> {
    boolean test(T t);
}
```

O `T` representa o tipo genérico que será avaliado.

O método `test()` recebe um objeto e verifica se ele atende a determinada condição.

Retornos:

- `true`: o objeto atende à condição.
- `false`: o objeto não atende à condição.

Exemplo:

```java
Predicate<Product> pred = p -> p.getPrice() >= 100.0;
```

Nesse caso, o Predicate verifica se o preço do produto é maior ou igual a 100.

## 3. Implementando Predicate em uma classe separada

Assim como outras interfaces funcionais, podemos implementar Predicate em uma classe própria.

```java
public class ProductPredicate implements Predicate<Product> {

    @Override
    public boolean test(Product product) {
        return product.getPrice() >= 100.0;
    }
}
```

Utilização:

```java
ProductPredicate pred = new ProductPredicate();

System.out.println(pred.test(product));
```

Essa abordagem permite separar a lógica da condição em uma classe específica.

## 4. Utilizando Expressões Lambda

Como Predicate é uma interface funcional, podemos utilizar Lambda para simplificar sua implementação.

```java
Predicate<Product> pred = p -> p.getPrice() >= 100.0;
```

Nesse exemplo:

- `Predicate<Product>`: define que o Predicate trabalhará com objetos Product.
- `p`: representa o objeto recebido pelo método test().
- `p.getPrice() >= 100.0`: representa a condição avaliada.
- O resultado será `true` ou `false`.

## 5. Utilizando Predicate com removeIf()

O método `removeIf()` pertence à interface Collection e permite remover elementos de uma coleção com base em uma condição.

Exemplo:

```java
List<Product> products = new ArrayList<>();

products.add(new Product("Celular", 122.0));
products.add(new Product("Mouse", 250.0));
products.add(new Product("Abobora", 50.0));

Predicate<Product> pred = p -> p.getPrice() >= 100.0;

products.removeIf(pred);
```

Nesse exemplo, serão removidos todos os produtos cujo preço seja maior ou igual a 100.

O `removeIf()` utiliza o Predicate para avaliar cada elemento da coleção.

**Importante:** quando o Predicate retorna `true`, o elemento é removido. Quando retorna `false`, ele permanece na coleção.

Também podemos passar a Lambda diretamente:

```java
products.removeIf(p -> p.getPrice() >= 100.0);
```

## 6. Predicate com métodos estáticos e não estáticos

Também podemos utilizar referências de métodos (Method Reference) para implementar condições.

### Método estático

Na classe Product:

```java
public static boolean staticPredicate(Product p) {
    return p.getPrice() >= 100.0;
}
```

Utilização:

```java
Predicate<Product> pred = Product::staticPredicate;
```

Como o método é estático, utilizamos o nome da classe.

### Método não estático

Na classe Product:

```java
public boolean nonstaticPredicate() {
    return price >= 100.0;
}
```

Utilização:

```java
Predicate<Product> pred = Product::nonstaticPredicate;
```

Nesse caso, o método será chamado para cada objeto recebido pelo Predicate.

## 7. Métodos padrão do Predicate

A interface Predicate também disponibiliza métodos para combinar condições.

### and()

Combina duas condições. Ambas precisam retornar `true`.

```java
Predicate<Product> pred1 = p -> p.getPrice() >= 100.0;
Predicate<Product> pred2 = p -> p.getName().startsWith("M");

Predicate<Product> pred = pred1.and(pred2);
```

O produto precisa custar pelo menos 100 e começar com a letra M.

### or()

Combina duas condições. Pelo menos uma precisa retornar `true`.

```java
Predicate<Product> pred = pred1.or(pred2);
```

### negate()

Inverte o resultado da condição.

```java
Predicate<Product> pred = p -> p.getPrice() >= 100.0;

Predicate<Product> predNegate = pred.negate();
```

Agora o Predicate retornará `true` para produtos com preço inferior a 100.

## 8. Resumo

- `Predicate` é uma interface funcional e genérica.
- Seu método abstrato é `test()`.
- O método `test()` retorna um boolean (`true` ou `false`).
- É utilizado para criar condições e filtros.
- Pode ser implementado por uma classe separada ou Lambda.
- Também permite utilizar Method Reference.
- Pode ser combinado com `and()`, `or()` e `negate()`.
- É muito utilizado com `removeIf()`, Streams e outras operações de coleções.

## 9. Comparação com Comparator

Apesar dos nomes semelhantes, possuem finalidades diferentes.

| Comparator | Predicate |
|---|---|
| Compara dois objetos. | Avalia uma condição sobre um objeto. |
| Método `compare()`. | Método `test()`. |
| Retorna um inteiro. | Retorna boolean. |
| Utilizado para ordenação. | Utilizado para filtros e validações. |

**Conceito-chave:** Predicate representa uma condição que pode ser testada sobre um objeto, permitindo trabalhar com filtros e operações funcionais de maneira mais flexível.
