# Comparator

## 1. O que é Comparator?

`Comparator` é uma interface funcional e genérica do Java utilizada para definir critérios personalizados de comparação e ordenação entre objetos.

Ela permite determinar como os elementos de uma coleção devem ser organizados, sem precisar modificar a classe original dos objetos.

Exemplo:
- Ordenar produtos pelo nome.
- Ordenar produtos pelo preço.
- Ordenar funcionários pelo salário.

Importação:

```java
import java.util.Comparator;
```

## 2. Como funciona?

A interface Comparator possui o método abstrato `compare()`.

```java
public interface Comparator<T> {
    int compare(T o1, T o2);
}
```

O método recebe dois objetos e retorna um número inteiro:

| Retorno | Significado |
|---|---|
| Negativo | O primeiro objeto vem antes do segundo. |
| Zero | Os objetos são equivalentes para o critério utilizado. |
| Positivo | O primeiro objeto vem depois do segundo. |

O `T` representa um tipo genérico, permitindo que Comparator trabalhe com diferentes tipos de objetos.

Exemplos:

```java
Comparator<Product> productComparator;
Comparator<Employee> employeeComparator;
Comparator<Integer> numberComparator;
```

## 3. Implementando Comparator em uma classe separada

Uma das maneiras de utilizar Comparator é criar uma classe específica que implemente essa interface.

```java
public class MyComparator implements Comparator<Product> {

    @Override
    public int compare(Product p1, Product p2) {
        return p1.getName().compareTo(p2.getName());
    }
}
```

Utilização:

```java
products.sort(new MyComparator());
```

Essa abordagem permite separar a lógica de comparação da classe Product.

## 4. Utilizando classe anônima

Também podemos implementar Comparator diretamente dentro de uma variável, sem precisar criar uma classe separada.

```java
Comparator<Product> comp = new Comparator<Product>() {

    @Override
    public int compare(Product p1, Product p2) {
        return p1.getName().compareTo(p2.getName());
    }
};

products.sort(comp);
```

Essa implementação é chamada de classe anônima, pois não possui um nome explícito.

## 5. Utilizando Expressões Lambda

Como Comparator é uma interface funcional, podemos utilizar expressões Lambda para simplificar sua implementação.

Uma interface funcional possui exatamente um método abstrato.

```java
Comparator<Product> comp = (p1, p2) -> {
    return p1.getName().toUpperCase()
            .compareTo(p2.getName().toUpperCase());
};

products.sort(comp);
```

A Lambda substitui a estrutura da classe anônima, tornando o código mais enxuto.

Também podemos simplificar ainda mais:

```java
Comparator<Product> comp = (p1, p2) ->
        p1.getName().compareToIgnoreCase(p2.getName());
```

Quando existe apenas uma expressão, podemos remover as chaves e o `return`.

## 6. Utilizando Comparator diretamente no sort()

Não precisamos necessariamente criar uma variável para armazenar o Comparator.

Podemos passar a expressão Lambda diretamente para o método `sort()`.

```java
products.sort((p1, p2) ->
        p1.getName().compareToIgnoreCase(p2.getName()));
```

## 7. Utilizando Comparator.comparing()

O Java também oferece métodos prontos para facilitar a comparação.

Podemos utilizar `Comparator.comparing()` junto com Method Reference.

```java
products.sort(Comparator.comparing(Product::getName));
```

Nesse exemplo, os produtos serão ordenados pelo nome em ordem crescente.

Também podemos ordenar pelo preço:

```java
products.sort(Comparator.comparing(Product::getPrice));
```

Para inverter a ordem:

```java
products.sort(Comparator.comparing(Product::getPrice).reversed());
```

## 8. Diferença entre Comparable e Comparator

Embora ambos sejam utilizados para comparação e ordenação de objetos, possuem finalidades diferentes.

| Comparable | Comparator |
|---|---|
| Define a ordenação natural do objeto. | Define critérios personalizados de ordenação. |
| Utiliza o método `compareTo()`. | Utiliza o método `compare()`. |
| É implementado na própria classe. | Pode ser implementado externamente. |
| Permite definir uma ordenação natural. | Permite criar diferentes critérios de ordenação. |

Exemplo de Comparable:

```java
public class Product implements Comparable<Product> {

    @Override
    public int compareTo(Product other) {
        return this.name.compareTo(other.name);
    }
}
```

Exemplo de Comparator:

```java
Comparator<Product> comp =
        Comparator.comparing(Product::getName);
```

## 9. Resumo

- `Comparator` é uma interface funcional e genérica.
- É utilizado para definir critérios personalizados de comparação entre objetos.
- Seu método abstrato é `compare()`.
- Pode ser implementado por uma classe separada ou classe anônima.
- Por ser uma interface funcional, permite utilizar expressões Lambda.
- `Comparator.comparing()` facilita a criação de critérios de ordenação.
- `reversed()` permite inverter a ordem da comparação.
- Pode ser utilizado com `List.sort()`.

**Conceito importante:** Comparator permite definir como os objetos serão comparados sem precisar alterar a implementação da classe original.
