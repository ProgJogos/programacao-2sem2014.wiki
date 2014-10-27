Nesta aula, vamos trabalhar com dois tipos básicos de coleções de dados: [listas](#listas-list) e [arrays](#arrays-vetores) (ou vetores, em português).

## Coleções

Uma coleção de dados é uma variável capaz de armazenar várias instâncias dentro dela. De certa forma, é uma maneira de nomear um grupo ou conjunto de dados para facilitar a criação de algoritmos. Por exemplo, pense em cardumes de peixes ou manadas de elefantes: tanto cardumes quanto manadas são formas de nomear conjuntos. Existe uma grande variedade de formas de armazenar coleções, no sentido de sua organização interna e funcionalidades, e vamos conhecer duas formas básicas mas bastante poderosas.

Tanto uma `List` quanto um *array* guardam apenas um tipo de dado. A principal diferença entre os dois tipos de coleção é sua flexibilidade: uma `List` pode aumentar e diminuir de tamanho com facilidade, enquanto um array tem uma capacidade máxima fixa. Ao mesmo tempo, arrays permitem elementos vazios, o que não é o caso com listas.

### Lista (`List`)

A classe `List`, que usamos para definir listas em C#, é parte da biblioteca `System.Collections.Generic`. Logo, para usar listas em um script, temos que importar essa bilbioteca (veja no exemplo abaixo). Uma coleção (assim como uma função) genérica significa que ela pode funcionar com qualquer classe, basta o seu tipo ser declarado usando a estrutura `<tipo>`.

A classe também contém uma série de propriedades e funções para auxiliar a manipulação dos elementos da lista e diversas operações coomo busca e contagem.

```c#
// para usar listas, é necessário
// importar a biblioteca Generic
// no topo do script
using System.Collections.Generic;

// declaração de lista de strings
List<string> palavras;

// inicialização de lista
palavras = new List<string>();

// acrescentar elementos
palavras.Add("banana");
palavras.Add("mesa");

// acesso de elemento atraves de colchetes
print(palavras[0]); // banana
print(palavras[1]); // mesa

// acessar numero de elementos
print (palavras.Count); // 2

// remover elementos
palavras.Remove("mesa");
print (palavras.Count); // 1
```

## Arrays (vetores)

Arrays (o termo em português é vetor) são coleções de dados que aceitam elementos de um único tipo. Sua declaração e uso são diferentes das listas, e operações com eles, por serem um tipo de coleção mais primitivo, tendem a ser um pouco mais difíceis. Ao mesmo tempo, é um dos tipos de coleções mais rápidos. Arrays também permitem a existência de elementos vazios (ou nulos), o que é interessante para a modelagem de alguns casos em jogos (*ex. casas vazias de um tabuleiro*). Arrays tem tamanho fixo: a criação ou acesso de elementos fora dessa capacidade irá gerar erros.

Uma outra capacidade interessante de arrays é a criação de arrays multi-dimensionais, ou matrizes. Com isso, podemos nos referir a elementos através de um par de coordenadas linha-coluna. Essa estrutura é bastante prática para jogos (*ex. tabuleiros, imagens*).

```c#
// declaração
float[] precos; // array de floats
int[] indices; // array de ints
GameObject[] cubos; // array de GameObjects

bool[,] tabuleiro; // matriz de bools

// inicialização
precos = new float[10];
tabuleiro = new bool[3,3];

// acessando elementos
precos[0] = 10;
precos[1] = 7;
tabuleiro[2, 1] = false;

// procurando elementos
print( System.Array.IndexOf(precos, 7) ); // 1

// percorrendo um array
foreach (float preco in precos)
{
    print("preço é: " + preco);
}
// escreve:
// preço é: 10
// preço é: 7
// preço é: 0
// preço é: 0
// preço é: 0
// preço é: 0
// preço é: 0
// preço é: 0
// preço é: 0
// preço é: 0
```

Uma outra forma de percorrer um array envolve usar um `for` para criar índices sucessivos, como no exemplo abaixo. Esta maneira é bastante útil para quando precisamos tanto de índices quanto de valores do array.

```c#
for (int i = 0; i < precos.Length; i++)
{
    print(precos[i]);
}
```

## Saiba mais

+ Docs: [List<T>](http://msdn.microsoft.com/pt-br/library/6sh2ey19(v=vs.110).aspx)
+ Docs: [List<T> na MSDN (EN)](http://msdn.microsoft.com/en-us/library/6sh2ey19(v=vs.110).aspx)
+ Vídeo: [Listas e dicionários (EN)](https://unity3d.com/pt/learn/tutorials/modules/intermediate/scripting/lists-and-dictionaries)
+ Vídeo: [Arrays (EN)](https://unity3d.com/pt/learn/tutorials/modules/beginner/scripting/arrays)
+ Artigo: [arrays](http://www.macoratti.net/10/05/c_arrays.htm)
+ Artigo: [Arrays - tutorial (EN)](http://msdn.microsoft.com/en-us/library/aa288453(v=vs.71).aspx)