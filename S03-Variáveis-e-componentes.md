Nas próximas semanas, vamos trabalhar uma série de conceitos de programação básica, sempre relacionando como aplicar esses conceitos no desencolvimento de jogos. Os exemplos de código serão sempre em `C#`. Nesta aula, vamos trabalhar diversos tipos de dados bastante utilizados em [`C#`](#tipos-de-dados-do-c) e na [Unity](#tipos-de-dados-da-unity). Depois, alguns [componentes](#componentes) bastante usados na Unty também são descritos.

## Variáveis

Como já dito anteriormente, `C#` é uma linguagem de tipos fortes, ou seja, qualquer nova função ou variável tem que ter seu tipo declarado. Em outras palavras, o tipo de coisa a ser guardada nessa caixinha identificada tem que ser avisado explicitamente.

Para nomear variáveis vamos seguir a convenção de começar seu nome com minúscula e depois capitalizar a primeira letra de cada palavra seguinte. 

```c#
bool gameOver = false;
int turnos = 0;
float variavelComMuitasPalavras = 0.5f;
```

### Tipos de dados do `C#`

Os tipos abaixo são chamados de *tipos de valor*, no sentido de que quando criamos uma nova variável destes tipos, copiamos o seu valor para a nova variável. Se o valor original for alterado, a cópia criada anteriormente não será afetada. Exemplo abaixo.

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

Este tipo de variável guarda textos, ou seja, sequências de caracteres. Podemos acessar `string`s inteiras ou então posições específicas, separando símbolos e letras. Confira no exemplo abaixo.

```unity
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

Além dos tipos de dados vistos acima, é interessante já ter uma ideia de quais tipos de componentes podemos utilziar na Unity. Esta é apenas uma primeira introdução e cada um destes componentes será explicado em mais detalhe adiante.

### Transform

![](http://docs.unity3d.com/uploads/Main/TransformExample1.png)

Componente básico, presente em todo GameObject. Representa a posição, rotação e escala do objeto no mundo do jogo. Nele, encontramos métodos e propriedade ligados à existência do objeto no mundo do jogo. Pode ser usado como um "atalho" para o objeto no código. Veja a [documentação](http://docs.unity3d.com/ScriptReference/Transform.html) para saber mais

### Gráficos

A exibição de objetos no jogo depende de componentes que façam essa função. Isso é tratado por componentes do tipo `Renderer`, que existem tanto para gráficos 2D quanto 3D. Esses componentes contém materiais, controlam a cor e sombras de um objeto. 

Alguns exemplos de componentes deste tipo são [`MeshRenderer`](http://docs.unity3d.com/Manual/class-MeshRenderer.html) e [`SpriteRenderer`](http://docs.unity3d.com/Manual/class-SpriteRenderer.html).

### Colliders

Componentes que controlam o volume e formato da existência física de um objeto. Normalmente, são o mais simples possíveis, para melhorar a performancae da simulação. Podem ter vários formatos e são diferentes para 2D e 3D. Contém métodos e propriedades que ajudam a detectar colisões e criar triggers (eventos que só acontecem em um determinado momento). São importantes para detecção de input por mouse e toque. 

Alguns exemplos de classes deste tipo são: [`BoxCollider`](http://docs.unity3d.com/Manual/class-BoxCollider.html), [`SphereCollider`](http://docs.unity3d.com/Manual/class-SphereCollider.html), [`CapsuleCollider`](http://docs.unity3d.com/Manual/class-CapsuleCollider.html).

### Rigidbody

![](http://docs.unity3d.com/uploads/Main/Inspector-Rigidbody.png)

Componente que regula a existência doo objeto dentro da simulação de física da Unity. Existe também em uma variante 2D ([`Rigidbody2D`]()). Contém métodos e propriedades como `AddForce` e `AddExplosionForce`, além de massa, velocidade e outros. É necessário para que objetos colidam com outros objetos de forma dinâmica e detectável no código. Saiba mais lendo a [documentação](http://docs.unity3d.com/Manual/RigidbodiesOverview.html).

