Nesta semana, vamos trabalhar o que são [**condições**](#condições) e [**estruturas de decisão**](#estruturas-de-decisão) em programação. Vamos estudar operadores lógicos e comparações, assim como ver algumas aplicações dessas estruturas em jogos.

## Condições

Condições podem ser entendidas como perguntas sobre o estado atual de um algoritmo. Toda condição, em programação, tem dois resultados possíveis: verdadeiro ou falso. Esse tipo de estrutura lógica é chamada de lógica booleana. 

Algumas vezes, as perguntas que queremos realizar são simples. ou seja, dependem de apenas uma determinada informação (*ex. o semáforo está verde?*). Outras vezes, precisamos de condições compostas, emvolvendo uma série de informações e com relações específicas entre elas (*ex. o semáforo está verde E nenhum carro está vindo?*). 

Para facilitar nosso trabalho ao elaborar condições e as relações entre elas, usamos operadores e variáveis booleanas.

### Operações lógicas

Assim como podemos usar operadopres aritméticos para alterar e manipular valores numéricos, temos alguns operadores lógicos para combinar e processar valores lógicos.

#### Operador NÃO (`!`)

O operador **não** (`!`) inverte o valor de uma expressão ou variável lógica. É útil para condições como "enquanto a condição X não for verdadeira".

```c#
print (!true); // false

bool gameOver = false;
print (!gameOver); // true
```

#### Operador E (`&&`)

O operador **e** (`&&`) combina duas variáveis ou expressões lógicas de forma que ambas devem ser verdadeiras para que o valor combinado seja também verdadeiro.

```c#
bool dia = true;
bool nublado = false;

print (dia && nublado); // false
nublado = true;
print (dia && nublado); // true
```

#### Operador OU (`||`)

O operador **ou** (`||`) combina duas expressões ou variáveis lógicas de forma que a combinação só é falsa se ambas as partes forem falsas. Tdoas as outras possibilidades são verdadeiras.

```c#
bool ganheiLoteria = true;
bool fuiViajar = false;

print (ganheiLoteria || fuiViajar); // true
ganheiLoteria = false;
print (ganheiLoteria || fuiViajar); // false

```

### Comparações e relações

Para descrever e testar o estado de um programa, fazemos uso tanto de variáveis e expressões lógicas como as vistas acima, como de comparações e relações entre valores. Com os operadores abaixo, podemos tornar as diferentes relações enter números e valores gerais em condições lógicas verdadeiras ou falsas (booleanas).

#### Igualdade (`==`) e desigualdade (`!=`)

A comparação por igualdade (`==`) retorna `true` se os dois lados do operador tiverem o mesmo valor (em *tipos de valor*) ou se tiverem o mesmo endereço em memória (em *tipos de referência*). Retorna `false` caso contrário. O inverso vale para o operador de desigualdade (`!=`).

```c#
// igualdade
print (1 == 1); // true
print (1 == 2); // false

// desigualdade
print (1 != 2); // true
print (1 != 1); // false

// exemplo usando variaveis numericas
int vidas = 5;
int sentidos = 5;
print (vidas == sentidos); // true
print (vidas != sentidos); // false
vidas++; // vidas tem 6 agora
print (vidas == sentidos); // false
print (vidas != sentidos); // true
```

#### Relacionais (`>, <, >=, <=`)

Os operadores de **maior** `>`, **menor** `<`, **maior-igual** `>=` e **menor-igual** `<=` permitem a criação de condições relacionais variadas entre valores numéricos.

```c#
int hora = 8;
print (hora >= 6); // true
print (hora < 6); // false
```

## Estruturas de decisão

Estruturas de decisão usam condições para alternar o fluxo de operações dependendo de uma determinada situação. Na hora de traduzir esse tipo de estrutura para código, podemos utilizar algumas formas, detalhadas a seguir.

#### Se (`if`)

O **if** é usado quando apenas o lado verdadeiro de uma condição tem operações específicas.

![Fluxograma SE](https://dl.dropboxusercontent.com/u/18325132/IMGS/Fluxo_SE.svg)

```c#
bool dia = true;

if (dia) {
    print ("Bom dia!);
}

int horas = 13;

if (horas >= 12) {
    print ("Depois do meio-dia.");
}
```

#### Se - senão (`if - else`)

O **if - else** nos permite definir operações específicas tanto para condições verdadeiras quanto para sua negação.

![Fluxograma Se - senão](https://dl.dropboxusercontent.com/u/18325132/IMGS/Fluxo_SE-SENAO.svg)

```c#
bool dia = true;

if (dia) {
    print ("Bom dia!);
}
else {
    print ("Boa noite!");
}

int horas = 13;

if (horas >= 12) {
    print ("Depois do meio-dia.");
}
else {
    print ("Antes do meio-dia.");
}
```

#### Se - senão se - senão (`if - else if - else`)

O **if - else if - else** é útil quando temos operações específicas no caso de uma condição verdadeira e sua negação tem como primeira operação uma nova condição.

![Fluxograma Se - senão se  - senão](https://dl.dropboxusercontent.com/u/18325132/IMGS/Fluxo_SE-SENAOSE-SENAO.svg)

```c#
int horas = 13;

if (horas <= 5) {
    print ("Madrugada.");
}
else if (horas <= 12) {
    print ("Manhã.");
}
else if (horas <= 18) {
    print ("Tarde.");
}
else {
    print ("Noite.");
}
```

#### Escolha - caso (`switch - case`)

A estrutura de *escolha - caso* é semelhante à estrutura anterior (*se - senão se - senão*), mas apresenta uma série de facilidades para determinadas situações, quando:

1. A comparação é com *valores literais*;
2. A comparação é de *igualdade*;
3. Serão realizadas *múltiplas comparações*;

Ela permite definir lógicas para valores não previstos inicialmente (`default`) e facilita a leitura de escolhas entre múltiplas opções. Exemplos: inputs, múltipla escolhas, casos com valores pré-definidos e específicos.

![Fluxograma Escolha](https://dl.dropboxusercontent.com/u/18325132/IMGS/Fluxo_ESCOLHA.svg)

```c#
int voto; // o numero selecionado
int totalPartidoA; // numero do partido: 1
int totalPartidoB; // numero do partido: 2
int totalPartidoC; // numero do partido: 3

switch (voto) {
case 1 : 
    totalPartidoA++;
    break;
case 2 : 
    totalPartidoB++;
    break;
case 3 : 
    totalPartidoC++;
    break;
case 0 :
    print ("Voto em branco!");
    break;
default :
    print ("Voto nulo!");
    break;
} // fim: switch
```

## Referências

> Link: [Lista de operadores em C# (PT-BR)](http://msdn.microsoft.com/pt-br/library/6a71f45d.aspx).

> Link: [Operadores lógicos e de comparação em `C#` (EN)](http://www.techotopia.com/index.php/C_Sharp_Operators_and_Expressions).

> Gibson, Jeremy. **Introduction to Game Design, Prototyping, and Development: From Concept to Playable Game with Unity and C#**. Pearson Education. Capítulo 20.