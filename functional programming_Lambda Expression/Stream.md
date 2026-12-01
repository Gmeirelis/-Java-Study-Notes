# Stream API em Java

## 1. O que é Stream API?

A Stream API foi introduzida no Java 8 e permite processar coleções de dados de maneira funcional.

Com ela, podemos realizar operações como:

- Filtrar elementos.
- Transformar dados.
- Ordenar elementos.
- Percorrer coleções.
- Encontrar elementos.
- Calcular valores.
- Agrupar informações.
- Realizar operações matemáticas.

**Importante:** Stream não é uma estrutura de armazenamento de dados. Ela processa elementos provenientes de uma fonte, como uma `List`, `Set` ou array.

## 2. Criando um Stream

Podemos criar um Stream a partir de uma coleção utilizando o método `stream()`.

```java
List<Product> products = new ArrayList<>();

products.add(new Product("celular", 122));
products.add(new Product("mouse", 250.0));
products.add(new Product("abobora", 50.0));

Stream<Product> stream = products.stream();
```

Importação:

```java
import java.util.stream.Stream;
```

Também podemos criar Streams diretamente:

```java
Stream<String> stream = Stream.of("Java", "Python", "C++");
```

## 3. Estrutura de uma operação Stream

Normalmente, trabalhamos com três etapas:

1. Fonte de dados: de onde vêm os elementos.
2. Operações intermediárias: processam os elementos.
3. Operação terminal: executa o processamento e produz um resultado.

Exemplo:

```java
List<String> names = products.stream()
        .filter(p -> p.getPrice() > 100)
        .map(p -> p.getName().toUpperCase())
        .collect(Collectors.toList());
```

Explicação:

- `stream()`: cria o Stream.
- `filter()`: filtra os produtos com preço maior que 100.
- `map()`: transforma os produtos em nomes maiúsculos.
- `collect()`: coleta os resultados em uma List.

## 4. Operações intermediárias

As operações intermediárias retornam outro Stream, permitindo encadear várias operações.

### 4.1 filter()

Utilizado para filtrar elementos de acordo com uma condição.

```java
List<Product> result = products.stream()
        .filter(p -> p.getPrice() > 100)
        .collect(Collectors.toList());
```

Retorna somente produtos com preço maior que 100.

O `filter()` trabalha com a interface funcional `Predicate<T>`, que retorna um boolean.

### 4.2 map()

Utilizado para transformar elementos.

```java
List<String> names = products.stream()
        .map(p -> p.getName().toUpperCase())
        .collect(Collectors.toList());
```

Transforma cada Product em uma String contendo seu nome em letras maiúsculas.

O `map()` trabalha com a interface funcional `Function<T, R>`.

### 4.3 sorted()

Utilizado para ordenar os elementos.

Ordem natural:

```java
List<String> names = products.stream()
        .map(Product::getName)
        .sorted()
        .collect(Collectors.toList());
```

Utilizando Comparator:

```java
List<Product> result = products.stream()
        .sorted(Comparator.comparing(Product::getPrice))
        .collect(Collectors.toList());
```

Ordem decrescente:

```java
List<Product> result = products.stream()
        .sorted(Comparator.comparing(Product::getPrice).reversed())
        .collect(Collectors.toList());
```

### 4.4 distinct()

Remove elementos duplicados, considerando o mecanismo de igualdade (`equals()` e `hashCode()`).

```java
List<Integer> numbers = Arrays.asList(10, 20, 20, 30, 30);

List<Integer> result = numbers.stream()
        .distinct()
        .collect(Collectors.toList());
```

Resultado:

```text
10
20
30
```

### 4.5 limit()

Limita a quantidade de elementos retornados.

```java
List<Product> result = products.stream()
        .limit(2)
        .collect(Collectors.toList());
```

Retorna somente os dois primeiros elementos.

### 4.6 skip()

Ignora uma quantidade de elementos.

```java
List<Product> result = products.stream()
        .skip(2)
        .collect(Collectors.toList());
```

Ignora os dois primeiros elementos.

### 4.7 peek()

Permite observar os elementos durante o processamento, sendo útil principalmente para depuração.

```java
products.stream()
        .peek(p -> System.out.println("Produto: " + p))
        .filter(p -> p.getPrice() > 100)
        .collect(Collectors.toList());
```

**Atenção:** `peek()` não deve ser utilizado como substituto de operações destinadas a modificar dados ou executar efeitos colaterais.

## 5. Operações terminais

As operações terminais encerram o processamento do Stream e produzem um resultado ou executam uma ação.

### 5.1 collect()

Utilizado para coletar os elementos processados em uma estrutura de dados.

```java
List<String> names = products.stream()
        .map(Product::getName)
        .collect(Collectors.toList());
```

Também podemos coletar em um Set:

```java
Set<String> names = products.stream()
        .map(Product::getName)
        .collect(Collectors.toSet());
```

### 5.2 forEach()

Percorre os elementos e executa uma ação para cada um.

```java
products.stream()
        .forEach(p -> System.out.println(p.getName()));
```

Também podemos utilizar Method Reference:

```java
products.stream()
        .map(Product::getName)
        .forEach(System.out::println);
```

O `forEach()` trabalha com a interface funcional `Consumer<T>`.

### 5.3 count()

Retorna a quantidade de elementos.

```java
long quantity = products.stream()
        .count();
```

Também podemos contar elementos filtrados:

```java
long quantity = products.stream()
        .filter(p -> p.getPrice() > 100)
        .count();
```

### 5.4 min() e max()

Encontram o menor e o maior elemento de acordo com um Comparator.

```java
Optional<Product> min = products.stream()
        .min(Comparator.comparing(Product::getPrice));

Optional<Product> max = products.stream()
        .max(Comparator.comparing(Product::getPrice));
```

Retornam `Optional` porque o Stream pode estar vazio.

### 5.5 findFirst()

Retorna o primeiro elemento encontrado.

```java
Optional<Product> result = products.stream()
        .filter(p -> p.getPrice() > 100)
        .findFirst();
```

### 5.6 findAny()

Retorna algum elemento encontrado.

```java
Optional<Product> result = products.stream()
        .filter(p -> p.getPrice() > 100)
        .findAny();
```

É especialmente útil em operações paralelas, nas quais não existe necessariamente uma garantia de qual elemento será encontrado primeiro.

### 5.7 anyMatch()

Verifica se pelo menos um elemento atende à condição.

```java
boolean result = products.stream()
        .anyMatch(p -> p.getPrice() > 200);
```

### 5.8 allMatch()

Verifica se todos os elementos atendem à condição.

```java
boolean result = products.stream()
        .allMatch(p -> p.getPrice() > 0);
```

### 5.9 noneMatch()

Verifica se nenhum elemento atende à condição.

```java
boolean result = products.stream()
        .noneMatch(p -> p.getPrice() < 0);
```

## 6. Operações matemáticas com Stream

Podemos trabalhar com valores numéricos utilizando Streams especializados.

### mapToInt()

Transforma os elementos em valores inteiros.

```java
int total = products.stream()
        .mapToInt(p -> (int) p.getPrice())
        .sum();
```

### mapToDouble()

Transforma os elementos em valores double.

```java
double total = products.stream()
        .mapToDouble(Product::getPrice)
        .sum();
```

### average()

Calcula a média dos valores.

```java
OptionalDouble average = products.stream()
        .mapToDouble(Product::getPrice)
        .average();
```

### summaryStatistics()

Retorna estatísticas dos valores numéricos.

```java
DoubleSummaryStatistics stats = products.stream()
        .mapToDouble(Product::getPrice)
        .summaryStatistics();

System.out.println("Quantidade: " + stats.getCount());
System.out.println("Soma: " + stats.getSum());
System.out.println("Média: " + stats.getAverage());
System.out.println("Menor: " + stats.getMin());
System.out.println("Maior: " + stats.getMax());
```

## 7. Collectors

A classe `Collectors` disponibiliza métodos para realizar operações de coleta e agrupamento.

Importação:

```java
import java.util.stream.Collectors;
```

### toList()

Coleta os elementos em uma lista.

```java
List<String> names = products.stream()
        .map(Product::getName)
        .collect(Collectors.toList());
```

### toSet()

Coleta os elementos em um conjunto.

```java
Set<String> names = products.stream()
        .map(Product::getName)
        .collect(Collectors.toSet());
```

### joining()

Junta elementos String em uma única String.

```java
String result = products.stream()
        .map(Product::getName)
        .collect(Collectors.joining(", "));

System.out.println(result);
```

Resultado:

```text
celular, mouse, abobora
```

### groupingBy()

Agrupa elementos de acordo com uma característica.

Exemplo:

```java
Map<Boolean, List<Product>> result = products.stream()
        .collect(Collectors.groupingBy(p -> p.getPrice() > 100));
```

Nesse caso, os produtos são agrupados em dois grupos:

- `true`: produtos com preço maior que 100.
- `false`: produtos com preço menor ou igual a 100.

## 8. Stream e expressões Lambda

As operações Stream trabalham frequentemente com interfaces funcionais.

| Interface | Utilização na Stream | Retorno |
|---|---|---|
| Predicate | filter() | boolean |
| Function | map() | Outro objeto/valor |
| Consumer | forEach() | void |
| Comparator | sorted() | int |

Exemplo:

```java
products.stream()
        .filter(p -> p.getPrice() > 100)
        .map(p -> p.getName().toUpperCase())
        .forEach(System.out::println);
```

Nesse exemplo:

1. `filter()` utiliza Predicate.
2. `map()` utiliza Function.
3. `forEach()` utiliza Consumer.

## 9. Características importantes da Stream API

**1. Não modifica a coleção original automaticamente.**

As operações produzem novos resultados, sem alterar a coleção de origem por padrão.

**2. Stream não pode ser reutilizado.**

Depois de executar uma operação terminal, não podemos utilizar novamente o mesmo Stream.

```java
Stream<Product> stream = products.stream();

stream.forEach(System.out::println);

// Erro: Stream já foi consumido.
stream.forEach(System.out::println);
```

**3. Lazy Evaluation (avaliação preguiçosa).**

As operações intermediárias não são executadas imediatamente. O processamento acontece quando uma operação terminal é chamada.

**4. Encadeamento de operações.**

Podemos combinar diversas operações em uma única expressão.

**5. Não armazena dados.**

O Stream processa elementos de uma fonte de dados, mas não funciona como uma List ou Set.

## 10. ParallelStream

Permite processar elementos utilizando processamento paralelo.

```java
products.parallelStream()
        .forEach(System.out::println);
```

Diferentemente do Stream convencional, o ParallelStream pode processar elementos simultaneamente utilizando múltiplas threads.

Atenção:
- A ordem de execução pode variar.
- Nem toda operação fica mais rápida.
- Deve-se ter cuidado com operações que modificam estados compartilhados.

## 11. Resumo das principais operações

| Operação | Tipo | Finalidade |
|---|---|---|
| stream() | Criação | Cria um Stream |
| filter() | Intermediária | Filtra elementos |
| map() | Intermediária | Transforma elementos |
| sorted() | Intermediária | Ordena elementos |
| distinct() | Intermediária | Remove duplicados |
| limit() | Intermediária | Limita elementos |
| skip() | Intermediária | Ignora elementos |
| peek() | Intermediária | Observa elementos |
| collect() | Terminal | Coleta resultados |
| forEach() | Terminal | Percorre elementos |
| count() | Terminal | Conta elementos |
| min() | Terminal | Encontra o menor |
| max() | Terminal | Encontra o maior |
| findFirst() | Terminal | Encontra o primeiro |
| findAny() | Terminal | Encontra algum |
| anyMatch() | Terminal | Verifica se algum atende |
| allMatch() | Terminal | Verifica se todos atendem |
| noneMatch() | Terminal | Verifica se nenhum atende |
| reduce() | Terminal | Combina elementos em um resultado |

## 12. Conclusão

A Stream API permite escrever códigos mais expressivos e organizados para manipulação de coleções.

Seu uso é muito comum em aplicações Java, especialmente quando precisamos filtrar, transformar e processar informações.

É importante dominar principalmente:

- filter()
- map()
- sorted()
- collect()
- forEach()
- reduce()
- anyMatch()
- allMatch()
- Collectors
- Optional

Essas operações formam uma base importante para trabalhar com Java Backend e posteriormente com Spring Boot.
