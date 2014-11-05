Nesta aula vamos trabalhar os fundamentos da chamada **programação orientada a objetos**. Vamos conhecer e criar [classes](#classes) e aprender a utilizar [objetos](#objetos). Também serão discutidos os conceitos de [herança](#herança), [encapsulamento](#encapsulamento) e [polimorfismo](#polimorfismo). Também vamos falar um pouco de [componentes da Unity](#componentes-e-monobehaviour).

## [Programação orientada a objetos](http://pt.wikipedia.org/wiki/Orienta%C3%A7%C3%A3o_a_objetos)

> A orientação a objetos é um modelo de análise, projeto e programação de sistemas de software baseado na composição e interação entre diversas unidades de software chamadas de objetos.

Para definir esses objetos, utilizamos uma estrutura chamada [classe](#classes). Na programação orientada a objetos, implementa-se um conjunto de classes que definem os objetos presentes no sistema de software. Cada classe determina o comportamento (definido nos *métodos*) e estados possíveis (*atributos*) de seus objetos, assim como o relacionamento com outros objetos. Os atributos e métodos de uma classe são alguns dos membros que ela pode ter. Mais adiante no curso vamos ver outros tipos de membros, como *eventos*, *delegates* e *propriedades*.

### Classes

> Uma classe é uma construção que permite que você crie seus próprios tipos personalizados, agrupando variáveis de outros tipos, métodos e eventos. Uma classe é como um modelo. Define os dados e comportamento de um tipo. Se a classe não é declarada como estática (STATIC), o código do cliente pode ser usado por meio da criação de objetos de ou de instâncias de que são atribuídas a uma variável. [MSDN](http://msdn.microsoft.com/pt-br/library/x9afc042.aspx)

Classes podem também ser [estáticas](http://msdn.microsoft.com/pt-br/library/79b3xss3.aspx), ou seja, classes que não podem ser instanciadas. Você acessa os membros (atributos e métodos) através da própria classe. É bastante comum para a criação de classes de utilidades (*ex. Input, Mathf, Application*) e para criar algum estado global acessível em todo o programa. 

Veja o exemplo de classe abaixo.

```c#
public class Item
{
    // atributos / variaveis
    public float peso;
    public int preco;
    
    // função construtora
    public Item (float peso, int preco)
    {
        this.peso = peso;
        this.preco = preco;
    }

    // método / função
    public void Descrever ()
    {
        Debug.Log ("Item pesa " + peso + " e custa " + preco);
    }
}
```

#### Construtores

> Construtores são os métodos da classe que são executados automaticamente quando um objeto de um determinado tipo é criado. Os construtores geralmente inicializam os membros de dados do novo objeto. Um construtor pode executar apenas uma vez quando uma classe é criada. Além disso, o código no construtor é sempre executado antes de qualquer outro código em uma classe.

#### Propriedades

É uma forma de definir como um atributo será alterado. É um tipo de proteção em torno de um atributo, utilizando duas funções especiais `get` e `set`. Ao utilizar propriedades, você dá acesso a uma variável, mas define o que acontece cada vez que ela é alterada (`set`) ou consultada (`get`). Também é possível criar propriedades que permitem apenas a leitura, ao se omitir o seu `set`. Propriedades são bastante práticas para quando mudar o valor de uma variável / atributo tem implicações em outras partes da classe.

```csharp

```

### Objetos

> Uma definição de classe ou de estrutura é como um modelo que especifica o que o tipo pode fazer. Um objeto é basicamente um bloco de memória que foi atribuído e configurado de acordo com o modelo. Um programa pode criar vários objetos da mesma classe. Os objetos são chamados também instâncias, e podem ser armazenados em uma variável chamada ou matriz ou na coleção. O código do cliente é o código que usa essas variáveis para chamar os métodos e para acessar as propriedades públicas do objeto. Em uma linguagem orientada a objeto como C#, um programa típico consiste em vários objetos que interagem dinamicamente. [MSDN](http://msdn.microsoft.com/pt-br/library/ms173110.aspx)

Novas instâncias de uma classe são criadas através dos [construtores](#contrutores) já mencionados. Se tentarmos acessar uma variável ou método de uma classe antes de usarmos o construtor, teremos um erro de acesso a nulo (`NullReferenceException`). Veja o exemplo abaixo.

```c#
// variavel que guarda uma instancia de Item
public Item pocao;

print ( pocao.peso ); // Erro, pocao é nula

// criamos uma nova instancia 
// e guardamos na variavel pocao
pocao = new Item (2f, 200);

print ( pocao.peso ); // 2
```

---

### Herança

De forma simplificada, o conceito de **herança** descreve a habilidade de se criarem novas classes baseadas em uma classe existente. A *subclasse* criada assim conhece todos os membros da *superclasse* de que herda e pode criar novas funcionalidades e estados.

> A herança permite a você criar novas classes que reutilizam, estendem e modificam o comportamento que está definido em outras classes. As classe cujos membros são herdados é chamada de classe base, e a classe que herda a esses membros é chamado de classe a derivada. Uma classe derivada pode ter somente uma classe base direta. [MSDN](http://msdn.microsoft.com/pt-br/library/ms173149.aspx)

```c#
// classe que não herda de ninguém
public class Item
{
    public float peso;
    public int preco;
    
    public Item (float peso, int preco)
    {
        this.peso = peso;
        this.preco = preco;
    }
}

// sub-classe com construtor
public class Arma : Item
{
    public float ataque;
    public int durabilidade;
    
    public Arma (float peso, int preco, float ataque)
        : base (peso, preco)
    {
        this._ataque
        this._durabilidade = 100;
    }
}

// exemplos de uso
Arma espada = new Arma (5, 200, 10);
print (espada.ataque); // 10
print (espada.peso); // 5

Item livro = new Item (1, 500);
print (livro.peso); // 1
print (livro.ataque); // ERRO!
```

### Encapsulamento

> De acordo com o princípio de encapsulamento, uma classe ou estrutura pode especificar qual a capacidade de acesso de cada um dos seus membros para codificar fora da classe ou estrutura. Os métodos e variáveis que não são destinados ao uso fora da classe podem estar ocultos para limitar o potencial para erros de codificação ou explorações maliciosas. [MSDN](http://msdn.microsoft.com/pt-br/library/ms173109.aspx)

Para definir encapsulamento de cada membro da classe, usamos os modificadores de acesso `public`, `private` e `protected`.

### Polimorfismo

**Polimorfismo** significa que você pode ter múltiplas classes que podem ser usadas intercambiavelmente, mesmo que cada classe implemente as mesmas propriedades e métodos de modos diferentes. Exemplos em breve.

### Componentes e `MonoBehaviour`

Cada script e componente na Unity deriva de uma superclasse chamada [`MonoBehaviour`](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html). É essa classe que define funções-evento como `Start`, `Update` ou `OnCollisionEnter`. Qualquer script que será anexado a um `GameObject` deve derivar dessa classe.

## Saiba mais

+ Artigo: [Orientação a objetos (Wikipedia)](http://pt.wikipedia.org/wiki/Orienta%C3%A7%C3%A3o_a_objetos)
+ Artigo: [Guia de programação orientada a objetos da MSDN](http://msdn.microsoft.com/pt-br/library/dd460654.aspx)
+ Artigo: [MSDN - Classes](http://msdn.microsoft.com/pt-br/library/x9afc042.aspx)
+ Artigo: [MSDN - Classes estáticas](http://msdn.microsoft.com/pt-br/library/79b3xss3.aspx)
+ Artigo: [MSDN - Objetos](http://msdn.microsoft.com/pt-br/library/ms173110.aspx)
+ Artigo: [MSDN - Herança](http://msdn.microsoft.com/pt-br/library/ms173149.aspx)
+ Artigo: [Usando construtores em heranças (EN)](http://www.dotnetperls.com/base)
+ Docs: [GameObject (EN)](http://docs.unity3d.com/ScriptReference/GameObject.html)
+ Docs: [MonoBehaviour (EN)](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
+ Gibson, Jeremy. Introduction to Game Design, Prototyping, and Development: From Concept to Playable Game with Unity and C# (p. 379). Pearson Education. Capítulo 25.