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

```c#
// declaracao seguida de inicializacao
string nomePersonagem;
nomePersonagem = "Mazzaropi";

// declaracao e inicializacao juntas
string nomePersonagem = "Mazzaropi";
print (nomePersonagem[0]); // escreve M na tela
```

### Tipos de dados da Unity

Os tipos de dados acima são parte da própria linguagem `C#`. Abaixo, vamos conhecer alguns tipos de dados criados especificamente pela Unity para facilitar o desenvolvimento de jogos. 

Muitas dessas classes têm funções e propriedades *de instância*, que dependem e alteram as informações de uma instância daquela classe apenas. Elas também têm o que chamamos de funções e propriedades de classe (ou *estáticas*), que estão atreladas à definiçãod a classe em si e podem ser acessadas diretamente, sem depender de instâncias prévias. Nos exemplos abaixo será possível ver essa distinção na prática.

#### [`Vector3`](http://docs.unity3d.com/ScriptReference/Vector3.html)

É basicamente a representação numérica de uma posição ou direção em um espaço tri-dimensaional. Consiste em três `float`s, x, y e z, além de uma série de propriedades e funções para facilitar a manipulação de vetores. Exemplo abaixo.

```c#
// declaracao seguida de inicializacao
Vector3 posicao;
posicao = new Vector3 (0f, 3f, 4f);

// propriedades e funções de instância
print (posicao.x) // escreve 0 na tela
print (posicao.y) // escreve 3 na tela
print (posicao.z) // escreve 4 na tela
print (posicao.magnitude) // escreve 5 na tela
print (posicao.Normalize()) // escreve (0, 0.6f, 0.8f)

// propriedades e funções de classe / estaticas
print (Vector3.zero);  // (0,0,0) 
print (Vector3.one);  // (1,1,1)
print (Vector3.right);  // (1,0,0)
print (Vector3.up);  // (0,1,0)
print (Vector3.forward);  // (0,0,1)
Vector3.Cross (vetorA, vetorB); // calcula o produto vetorial entre dois vetores
```

#### [`Color`](http://docs.unity3d.com/ScriptReference/Color.html)

É a representação numérica de uma cor no espaço RGB. Cores na tela do computador são representadas pelo seu valor em vermelho (r), verde (g) e azul (b). Um outro canal de informação, chamado de *alfa ou alpha*, é usado para representar transparência. Na Unity, os valores de cada um dos componentes são um `float` que varia de 0 a 1.

```c#
// cria nova cor. se alfa não for definido, será opaco
Color verdeEscuro = new Color (0f, 0.25f, 0f);
Color vermelhoEscuroTransparente = new Color (0.25f, 0f, 0f, 0.5f);

// propriedades de instancia
print (verdeEscuro.r); // escreve 0f
print (verdeEscuro.g); // escreve 0.25f
print (verdeEscuro.b); // escreve 0f
print (verdeEscuro.a); // escreve 1f

// propriedades de classe
Color.red; // vermelho sólido (1, 0, 0, 1)
Color.red; // verde sólido (0, 1, 0, 1)
Color.red; // azul sólido (0, 0, 1, 1)
Color.clear; // transparente total (0, 0, 0, 0)

```

#### [`Quaternion`](http://docs.unity3d.com/ScriptReference/Quaternion.html)

É uma estrutura bastante compelxa internamente, que serve apra representar rotações sem que ocorra o problema chamado de [trava gimbal](http://en.wikipedia.org/wiki/Gimbal_lock), em que um eixo "gruda" em outro e informação é perdida. Para definir rotações, dizemos quantos graus em cada eixo (x, y e z) formam essa rotação. No código, isso é feito através da propriedade `eulerAngles` e da função de classe `Quaternion.Euler()`.

```c#
// exemplo de definição de rotação
Quaternion olharParaCima45Graus = Quaternion.Euler( -45f, 0f, 0f );

// a propriedade rotation do transform é um Quaternion
// aqui, ela recebe um novo Quaternion com uma rotacao
// entre a atual e a identidade (neutra)
transform.rotation = Quaternion.RotateTowards (transform.rotation, Quaternion.identity, 10f);
``` 

#### [`Mathf`](http://docs.unity3d.com/ScriptReference/Mathf.html)

Esta classe é uma certa exceção em relação às classes anteriores. Ela é completamente estática e sua principal funcionalidade é dar acesso a uma grande biblioteca de funções matemáticas bastante úteis. Aqui estão alguns exemplos.

```c#
// todas as funcoes e propriedades sao estaticas
Mathf.Sin( x); // Computes the sine of x Mathf.Cos( x); // .Tan(), .Asin(), .Acos(), & .Atan() are also available
print( Mathf.PI); // 3.141593;
Mathf.Min( 2, 3, 1 ); // 1, o menor de 3 números (float ou int) 
Mathf.Max( 2, 3, 1 ); // 3, o maior de 3 números (float ou int) 
Mathf.Round( 1.75f ); // 2, arredonda para inteiro mais próximo 
Mathf.Ceil( 1.75f ); // 2, arredonda para cima Mathf.Floor( 1.75f ); // 1, arredonda para baixo
``` 

#### [`GameObject`](http://docs.unity3d.com/ScriptReference/GameObject.html)

É a classe-base de todos os objetos em cenas da Unity. Tudo que você vê na tela é uma derivação desta classe. `GameObject` podem ter referências a vários **componentes**, incluindo todos descritos mais adiante. Abaixo estão alguns exemplos de variáveis e funções.

```c#
GameObject gObj = new GameObject("meuGO"); // cria um GO chamado meuObj 
print (gObj.name); // meuGO, o nome do GameObject gObj 
Transform trans = gObj.GetComponent<Transform >(); // trans será uma referência ao componente Transform do gObj
Transform trans2 = gObj.transform; // um atalho para o mesmo Transform
gObj.SetActive(false); // Desliga gObj, deixando-o invisível

// funções de classe / estaticas
GameObject.Find("meuGO"); // procura um GO pror nome e retorna uma referencia
```

O método `GetComponent<>()` é muito importante. Através dele, podemos acessar qualquer componente, inclusive os criados por nós, que estejam atrelados a esta instância de `GameObject`. O tipo do componente que queremos acessar é colocado entre a `<____>`, como no exemplo acima. 

## Componentes

Além dos tipos de dados vistos acima, é interessante já ter uma ideia de quais tipos de componentes podemos utilizar na Unity. Os componentes de um objeto podem ser visualizados no painel *Inspector* quando selecionamos esse objeto no painel *Hierarchy* ou na *Scene*. Esta é apenas uma primeira introdução e cada um destes componentes será explicado em mais detalhe adiante. Todo component é derivado de uma classe-pai [Component](http://docs.unity3d.com/ScriptReference/Component.html).

### Transform

![](http://docs.unity3d.com/uploads/Main/TransformExample1.png)

Componente básico, presente em todo GameObject. Representa a posição (`Vector3`), rotação (`Quaternion`) e escala (`Vector3`) do objeto no mundo do jogo. Nele, encontramos métodos e propriedade ligados à existência do objeto no mundo do jogo. Pode ser usado como um "atalho" para o objeto no código. Veja a [documentação](http://docs.unity3d.com/ScriptReference/Transform.html) para saber mais

### Gráficos

A exibição de objetos no jogo depende de componentes que façam essa função. Isso é tratado por componentes do tipo `Renderer`, que existem tanto para gráficos 2D quanto 3D. Esses componentes contém materiais, controlam a cor e sombras de um objeto. 

Alguns exemplos de componentes deste tipo são [`MeshRenderer`](http://docs.unity3d.com/Manual/class-MeshRenderer.html) e [`SpriteRenderer`](http://docs.unity3d.com/Manual/class-SpriteRenderer.html).

### Colliders

Componentes que controlam o volume e formato da existência física de um objeto. Normalmente, são o mais simples possíveis, para melhorar a performancae da simulação. Podem ter vários formatos e são diferentes para 2D e 3D. Contém métodos e propriedades que ajudam a detectar colisões e criar triggers (eventos que só acontecem em um determinado momento). São importantes para detecção de input por mouse e toque. 

Alguns exemplos de classes deste tipo são: [`BoxCollider`](http://docs.unity3d.com/Manual/class-BoxCollider.html), [`SphereCollider`](http://docs.unity3d.com/Manual/class-SphereCollider.html), [`CapsuleCollider`](http://docs.unity3d.com/Manual/class-CapsuleCollider.html).

### Rigidbody

![](http://docs.unity3d.com/uploads/Main/Inspector-Rigidbody.png)

Componente que regula a existência doo objeto dentro da simulação de física da Unity. Existe também em uma variante 2D ([`Rigidbody2D`]()). Contém métodos e propriedades como `AddForce` e `AddExplosionForce`, além de massa, velocidade e outros. É necessário para que objetos colidam com outros objetos de forma dinâmica e detectável no código. Saiba mais lendo a [documentação](http://docs.unity3d.com/Manual/RigidbodiesOverview.html).

## Referências

> Gibson, Jeremy. **Introduction to Game Design, Prototyping, and Development: From Concept to Playable Game with Unity and C#**. Pearson Education. Capítulo 19.