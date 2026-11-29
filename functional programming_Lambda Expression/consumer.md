# Consumer – Java

## 1. O que é Consumer?

`Consumer` é uma interface funcional e genérica do Java utilizada para executar uma operação sobre determinado objeto.

Diferentemente do Predicate, o Consumer não retorna um resultado. Ele recebe um objeto e executa alguma ação sobre ele.

É muito utilizado para:
- Atualizar informações de objetos.
- Imprimir elementos.
- Modificar atributos.
- Executar operações sobre coleções.

Importação:

```java
import java.util.function.Consumer;
```

## 2. Como funciona?

A interface Consumer possui um método abstrato chamado `accept()`.

Sua estrutura é:

```java
public interface Consumer<T> {
    void accept(T t);
}
```

O `T` representa o tipo genérico que será recebido.

O método `accept()` recebe um objeto e executa uma operação, mas não retorna nenhum valor (`void`).

## 3. Implementando Consumer em uma classe separada

Podemos implementar Consumer em uma classe própria.

Exemplo:

```java
public class PriceUpdate implements Consumer<Product> {

    @Override
    public void accept(Product p) {
        p.setPrice(p.getPrice() * 1.1);
    }
}
```

Nesse exemplo, estamos aumentando o preço do produto em 10%.

Utilização:

```java
PriceUpdate priceUpdate = new PriceUpdate();

products.forEach(priceUpdate);
```

## 4. Utilizando Expressões Lambda

Como Consumer é uma interface funcional, podemos utilizar Lambda para simplificar sua implementação.

```java
Consumer<Product> consumer = p -> {
    p.setPrice(p.getPrice() * 1.1);
};
```

Nesse exemplo:

- `Consumer<Product>`: define que o Consumer trabalhará com objetos Product.
- `p`: representa o objeto recebido pelo método accept().
- `p.setPrice()`: executa uma alteração no preço.
- Não existe retorno, pois o método accept() possui retorno void.

Também podemos simplificar:

```java
Consumer<Product> consumer = p -> p.setPrice(p.getPrice() * 1.1);
```

## 5. Utilizando Consumer com forEach()

O método `forEach()` permite percorrer uma coleção e executar uma operação para cada elemento.

Exemplo:

```java
products.forEach(product ->
        product.setPrice(product.getPrice() * 1.1)
);
```

Nesse caso, estamos aumentando o preço de todos os produtos em 10%.

Também podemos armazenar o Consumer em uma variável:

```java
Consumer<Product> consumer =
        p -> p.setPrice(p.getPrice() * 1.1);

products.forEach(consumer);
```

## 6. Consumer com métodos estáticos e não estáticos

Também podemos utilizar Method Reference para implementar um Consumer.

### Método estático

Na classe Product:

```java
public static void consumerStatic(Product p) {
    p.setPrice(p.getPrice() * 1.1);
}
```

Utilização:

```java
Consumer<Product> consumer = Product::consumerStatic;

products.forEach(consumer);
```

Como o método é estático, utilizamos o nome da classe.

### Método não estático

Na classe Product:

```java
public void nonConsumerStatic() {
    price = getPrice() * 1.1;
}
```

Utilização:

```java
Consumer<Product> consumer = Product::nonConsumerStatic;

products.forEach(consumer);
```

Nesse caso, o método será executado sobre cada objeto Product recebido.

## 7. Método andThen()

A interface Consumer também disponibiliza o método `andThen()`.

Ele permite executar duas operações em sequência sobre o mesmo objeto.

Exemplo:

```java
Consumer<Product> updatePrice =
        p -> p.setPrice(p.getPrice() * 1.1);

Consumer<Product> showProduct =
        p -> System.out.println(p);

Consumer<Product> action = updatePrice.andThen(showProduct);

products.forEach(action);
```

Nesse exemplo:

1. Primeiro, o preço do produto é atualizado.
2. Depois, o produto é exibido no console.

## 8. Resumo

- `Consumer` é uma interface funcional e genérica.
- Seu método abstrato é `accept()`.
- O método `accept()` possui retorno `void`.
- Recebe um objeto e executa uma operação sobre ele.
- Pode ser implementado por uma classe separada ou Lambda.
- Também permite utilizar Method Reference.
- Pode ser combinado com `andThen()`.
- É bastante utilizado com `forEach()`.

## 9. Comparação entre Comparator, Predicate e Consumer

| Interface | Método | Retorno | Finalidade |
|---|---|---|---|
| Comparator | `compare()` | int | Comparar e ordenar objetos |
| Predicate | `test()` | boolean | Avaliar condições |
| Consumer | `accept()` | void | Executar operações sobre objetos |

**Conceito-chave:** Consumer representa uma operação que recebe um objeto e executa uma ação sobre ele, sem retornar um resultado.
