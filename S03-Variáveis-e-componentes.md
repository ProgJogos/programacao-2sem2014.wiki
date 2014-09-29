Nas próximas semanas, vamos trabalhar uma série de conceitos de programação básica, sempre relacionando como aplicar esses conceitos no desencolvimento de jogos. Os exemplos de código serão sempre em `C#`. Nesta aula, vamos trabalhar diversos tipos de dados bastante utilizados em [`C#`](#tipos-de-dados-do-c) e na [Unity](#tipos-de-dados-da-unity). Depois, alguns [componentes](#componentes) bastante usados na Unty também são descritos.

## Variáveis

Como já dito anteriormente, `C#` é uma linguagem de tipos fortes, ou seja, qualquer nova função ou variável tem que ter seu tipo declarado. Em outras palavras, o tipo de coisa a ser guardada nessa caixinha identificada tem que ser avisado explicitamente.

### Tipos de dados do `C#`

Os tipos abaixo são chamados de tipos de valor, no sentido de que quando criamos uma nova variável destes tipos, copiamos o seu valor para a nova variável. Se o valor original for alterado, a cópia criada anteriormente não será afetada. Exemplo abaixo.

```c#
int varA = 10;
int varB = varA;
varA = 5;
print (varB); // escreve 10 no console
print (varB); // escreve 5 no console

```

#### `bool`

É chamada também de variável lógica ou booleana. Permite apenas dois valores: `true` ou `false`, equivalentes a verdadeiro ou falso. É bastante usada para auxilizar estruturas de decisão e condições lógicas no geral.

```c#
// declaracao seguida de inicializacao
bool colidiu;
colidiu = false;

// declaracao e inicializacao juntas
bool podePular = true;
```

#### `int`

Uma variável `int` guarda números inteiros positivos e negativos. Operações com números inteiros são rápidas e precisas, logo é uma boa ideia usá-los quando possível.

```c#
// declaracao seguida de inicializacao
int vidas;
vidas = 5;

// declaracao e inicializacao juntas
int vidas = 5;
```

#### `float`

São números com casas decimais, positivos ou negativos. O computador interpreta um `float` usando um sistema similar à notação científica, mas nós podemos usá-los sem adotar essa forma. É importante lembrar de adicionar um `f` ao final de valores literais do tipo `float`, para diferenciá-los de valores literais de tipo `double`. Veja no exemplo abaixo.

```c#
// declaracao seguida de inicializacao
float intencaoDeVoto;
intencaoDeVoto = 37.8f;

// declaracao e inicializacao juntas
float intencaoDeVoto = 37.8f;
```

#### `string`

```c#
// declaracao seguida de inicializacao
string nomePersonagem;
nomePersonagem = "Mazzaropi";

// declaracao e inicializacao juntas
string nomePersonagem = "Mazzaropi";
print (nomePersonagem[0]); // escreve M na tela
```

### Tipos de dados da Unity

#### `Vector3`

#### `Color`

#### `Quaternion`

#### `Mathf`

#### `GameObject`

## Componentes

