Nesta semana vamos discutir o que são videogames e computadores, seu [funcionamento](#como-funciona-um-computador), o que são [programas de computador](#o-que-%C3%A9-um-programa-de-computador), [algoritmos](#algoritmos) e [fluxogramas](#fluxogramas) e como podemos [usá-los para pensar sobre e fazer videogames](#e-os-videogames).

---
### VAMOS FAZER VIDEOGAMES!!1@!11!!

#### Mas... o que é um videogame?

Um videogame pode ser definido pelas suas características  internas, como sistemas, conflitos, mecânicas, estéticas, pela experiência de jogá-los, pelo seu papel cultural e social, enfim, por muitos ângulos. No entanto, para termos uma base prática de onde partirmos no contexto desta disciplina, vou adotar uma definição muito simples:

*Videogames são jogos mediados e modificados, em alguma medida, por dispositivos computacionais.*

Essa definição é cheia de buracos, como qualquer outra, e também deixa de lado toda a discussão de *o que é um jogo* (para uma discussão mais profunda da questão, vale a pena olhar o [seguinte artigo](http://gamestudies.org/1401/articles/arjoranta)).

![Videogame impresso?](http://www.hackthings.com/wp-content/uploads/2013/07/choosatron.jpg)
*Video game impresso? Este é o [Choosatron](http://choosatron.com/).*

Então, para poder criar e entender melhor videogames, precisamos saber de qual dispositivo computacional estamos falando e seu funcionamento, assim como precisamos saber como o jogo se relaciona com ele. Podemos falar de celulares, calculadoras, jogos de computador, consoles: todos são dispositivos computacionais. Para simplificar, vamos chamá-los todos de **computadores** por enquanto.

#### Como funciona um [computador](http://pt.wikipedia.org/wiki/Computador)?

Computadores são dispositivos complexos e diversos (a lista no parágrafo anterior já dá uma ideia, mas é bem mais do que isso). No entanto, existem similaridades entre muitos deles. Abaixo está uma listagem e descrição genérica de algumas dessas características:

+ **Processamento** : É uma das partes principais do hardware do computador e é responsável pelos cálculos, execução de tarefas e processamento de dados. é composto basicamente de duas partes, a primeira realizando operações lógicas e aritméticas e outra que cuida de controlar qual operação deve ser realizada e onde pegar e guardar os dados.
+ **Memória** : Lugar onde dados são guardados, antes, durante e depois de serem processados. Existem formas de memória rápidas (ex. *RAM*), médias (ex. *discos rígidos*) ou removíveis (ex. *pendrives*).
+ **Entrada e saída** : Existem múltiplas tecnologias e métodos para dar informação para o computador (**entrada**) ou receber de volta novas informações (**saída**). Podemos pensar no uso do computador em termos de uma interação mediada por interfaces: existe todo um campo de estudo em torno dessa ideia, a [interação humano-computador](http://pt.wikipedia.org/wiki/Intera%C3%A7%C3%A3o_humano-computador), que pensa nessa relação como uma forma de comunicação.

![Teclado!](http://o.aolcdn.com/hss/storage/adam/b2985b0a13dcfbfd23f9f928ae6d08a6/can100p.gif)
*Entrada de dados por teclado em [Canabalt 100](http://joon.be/portfolio/canabalt-100/).*

#### O que é um programa de computador?

Para organizar e aproveitar as relações entre esses componentes dos computadores, criamos programas ou [softwares](http://pt.wikipedia.org/wiki/Software). Programas buscam que o computador tenha um determinado comportamento, seja esse uma operação de suporte (ex. *sistemas operacionais*) ou uma forma de aplicação (ex. *editor de texto, videogame*).

Para criar programas precisamos definir instruções para o computador sobre como ele deve tratar determinados dados e que operações realziar. Essa definição é, muitas vezes, definida em **código**, depois **compilada** e finalmente **executada**.

##### Código

Escrevemos as instruções para o computador usando linguagens legíveis para nós, chamadas **linguagens de programação**. Assim como existem inúmeros idiomas para mediar a comunicação entre pessoas, existem inúmeras linguagens de programação usadas para os mais diversos fins. Cada uma favorece algumas estruturas de organização e tem funcionalidades específicas. 

##### Compilação

Os códigos textuais são compilados, ou seja, traduzidos para uma linguagem que o computador consegue entender. Esse processo é realizado por uma camada intermediária de software chamada **compilador**. Cada tipo de dispositivo computacional e cada linguagem precisa de compiladores próprios, já que o compilador tem que entender os dois lados da tradução.

##### Execução

Durante a execução de um programa, as instruções em **linguagem de máquina** criadas pelo compilador são efetuadas passo-a-passo pelo computador. Esse processo envolve os diversos componentes: entrada/saída de dados, memória e processador. Antigamente, essa execuçao seguia um único fluxo, ou seja, tinha apenas um caminho através das instruções da máquina. No entanto, com o desenvolvimento de processadores em paralelo, mais de uma instrução pode ser processa ao mesmo tempo (daí a vantagem de performance em processadores *dual core* ou *quad core*).

---
### Algoritmos

#### [Slides](https://docs.google.com/presentation/d/1Nu651Z1Br7VJHJYLJC_OzMDv3TSuKm1Hp0Ep--xzIVw/pub?start=false&loop=false&delayms=60000)

O código que usamos para representar um processo ou comportamento que queremos que um computador realize tem uma determinada estrutura. Isso é necessário para que seja viável a tradução dessas instruções para linguagem de máquina. Essa estrutura varia de linguagem para linguagem, mas podemos chamar seu fundamento lógico de [**algoritmo**](http://pt.wikipedia.org/wiki/Algoritmo).

> Um algoritmo é uma sequência finita de instruções bem definidas e não ambíguas, cada uma das quais pode ser executada mecanicamente em um período de tempo finito e com uma quantidade de esforço finita. O conceito de algoritmo é frequentemente ilustrado pelo exemplo de uma receita culinária, embora muitos algoritmos sejam mais complexos. - [Wikipédia](http://pt.wikipedia.org/wiki/Algoritmo).

Abaixo, um exemplo de algoritmo escrito em *pseudo-código* e depois na forma de [*fluxograma*](#fluxogramas).

```
Algoritmo "SomarDoisValores";
variável:
    SOMA,A,B: inteiro;
inicio
    Escreva("Digite um numero: ");
    Leia(A);
    escreva("Digite outro numero: ");
    leia(B);
    SOMA ← A + B;
    escreva(SOMA);
fim.
```

![Fluxograma : SomarDoisValores](https://dl.dropboxusercontent.com/u/18325132/IMGS/Fluxo1.png)

Quando criamos algoritmos (ou programamos computadores), estamos descrevendo a resolução de um problema ou a execução de um processo. É importante sempre pensar em *como representar problemas grandes em partes menores*, as quais podemos resolver com instruções simples e não-ambíguas. Os conceitos mais importantes para alcançar esse objetivo são as noções de **sequência**, **decisão** e **repetição**. Cada uma delas está explicada em mais detalhes abaixo.
 
+ **Sequência** : Cada instrução é executada em sequência, ou seja, a ordem importa. Cada instrução só "sabe" do estado atual de informações do processo. Ex. *Abrir a porta > Sair* vai funcionar, enquanto *Sair > Abrir a porta* não vai.
 
+ **Decisão** : Uma decisão permite prever uma condição do algoritmo e garantir que apenas instruções adequadas sejam executadas. Ela funciona com a ideia de **verdadeiro** se as condições previstas existirem ou **falso** se não. Ex. *Se a porta estiver destrancada > Abrir a porta*.

+ **Repetição** : Um dos grandes poderes dos computadores é não cansarem de repetir a mesma tarefa. Com isso, podemos repetir instruções até que uma condição seja alcançada ou enquanto algo for verdadeiro. Ex. *Enquanto a porta estiver trancada > Gire a chave*.

---
### Fluxogramas

Um [fluxograma](http://pt.wikipedia.org/wiki/Fluxograma) é um tipo de diagrama que representa o passo-a-passo de um processo, ou seja, pode representar um algoritmo. Não é melhor ou pior que outras formas, mas ajuda a compreensão de problemas por ser uma representação visual e flexível.

A ordem de leitura de um fluxograma é bastante importante, já que ela imita o fluxo de execução do mesmo, ou seja, a forma com que um computador executaria as instruções representadas. Começa-se pelo início ou cabeçalho e segue-se a sequência de flechas, realizando cada operação baseado no estado atual das informações.

#### Blocos básicos

No diagrama abaixo você encontra exemplos dos tipos mais importantes de blocos.

![Exemplo de fluxograma](https://dl.dropboxusercontent.com/u/18325132/IMGS/Exemplo%20de%20fluxograma.svg)

+ **Blocos de início / processo** : Indicam a execução de um processo, seja o definido no rpesente fluxograma ou outro externo.
+ **Operações** : Indicam operações básicas a serem executadas.
+ **Decisão** (condição) : Define uma expressão que define uma condição verdadeira ou falsa. Se a expressão for verdadeira, o fluxo segue por uma das bifurcações, se for falsa, a outra.
+ **Repetição** : As instruções dentro da estrutura vão se repetir enquanto a condição de repetição for verdadeira.
+ **Fim** : Bloco terminador do diagrama.

Mais adiante na disciplina, vamos estudar como transformar um fluxograma em código textual, para ser executado pela Unity. Algumas dicas podem ser vistas [aqui](https://docs.google.com/document/d/1yaYXRT9cBx9sRVOyrtCTEWAUW3GDzudVG18w_FdteQg/pub) (mas no caso são para Javascript, uma outra linguagem de programação).

---
### E os videogames?

Ok, falamos bastante sobre como programas de computador funcionam e são criados e também sobre como representar esse programas de forma esquemática. Agora, como aplicamos isso à criação de videogames?

Jogos são compostos de sistemas interconectados, inscritos nas regras e nos conhecimentos dos jogadores. Existem regras explícitas (ex. *rolar o dado e andar X casas*) e implícitas (ex. *não jogar os dados nos outros jogadores*), que são, em alguma medida, um pouco flexíveis. Computadores, no entanto, dependem de instruções claras, rígidas e bem-definidas. Programar jogos, de certa forma, é um processo de definir um jogo em termos compreensíveis para um computador.

Uma tarefa importante desse processo é transformar instruções complexas (e desconhecidas pelo computador) em instruções menores, discretas. Esse é um processo diverso, mas de forma resumida segue o seguinte fluxo:

1. Preparar uma descrição curta das principais regras, objetos e ações do jogo. Pode ter a forma de uma descrição breve de uma partida do jogo em questão.
2. Para cada objeto importante para a jogabilidade do jogo, descrever suas principais características, informações relacionadas. 
3. Depois, listar ações que cada objeto realiza ou pode realizar, assim como comportamentos que apresenta. É importante nesse momento pensar a relação com outros objetos e como essses afetam o objeto em questão.
4. Por último, preparar fluxogramas ou algoritmos para os principais comportamentos de cada objeto. Pode ser mais de um fluxograma se necessário, o objetivo é descrever nesses fluxogramas o passo-a-passo para cada ação e comportamento do objeto.

### Exemplo: Breakout

![Screenshot de Brakout](http://www.inkwallpaper.com/wp-content/uploads/2014/07/atari_breakout_background_photo.jpg)

O jogador controla uma raquete retangular que rebate uma bola em direção a um conjunto de blocos. Quando a bola bate em um bloco, ela o destrói. O objetivo do jogo é destruir todos os blocos sem deixar a bola cair abaixo da raquete do jogador.

#### Objetos

##### Raquete

Mais larga que alta, move-se em velocidade constante na parte de baixo da tela, somente na horizontal. Ela colide com com as paredes e com a bola, mas não sofre nenhum tipo de dano ou alteração no movimento. Guarda informações sobre: velocidade, direção, vidas.

##### Bola

Está sempre em movimento, colidindo com as paredes, a raquete e os blocos. A bola some quando vai para uma posição mais baixa que a raquete, fazendo o jogador perder uma vida e voltando depois para sua posição inicial. Quando colide com a parte de cima de um objeto (seja bloco ou raquete), muda sua velocidade vertical para o sentido contrário. Quando toca a lateral de um objeto, espelha sua velocidade horizontal. Guarda: velocidade, direção.

##### Blocos

Blocos são retângulos de cores variadas, em grande número pela fase. Quando são tocados pela bola, desaparecem e acrescentam pontos ao jogador.

##### Paredes

As paredes são retângulos que colidem com a raquete e a bola. Ficam sempre estáticos e estão em 3 lugares da fase, ao longo de suas bordas: no teto e nas duas laterais.

#### Ações por objeto

##### Raquete

+ *Movimento* : o movimento é apenas lateral, em velocidade constante no sentido em que o input (teclas direcionais ou WASD) do jogador apontar.
+ *Colisão* : quando a raquete colide com a parede, ela pára o movimento naquela direção.
+ *Morrer* : quando a bola passa da raquete, o jogador perde uma vida e a raquete volta para sua posição inicial.

##### Bola

+ *Movimento* : a bola sempre anda em diagonais de 45º, começando no centro inferior da tela e partindo na diagonal +x/+y. 
+ *Colisão com raquete* : nesse caso, a bola sempre inverte sua velocidad em y para positivo. Sua velocidade em x pode ser invertida, se a bola bater na metade mais próxima da raquete, ou não.
+ *Colisão com blocos e parede* : se a colisão for lateral, a velocidade em x da bola é invertida e a sua velocidade em y é mantida. Se a colisão for vertical, a coponente em y é invertida e a em x se mantém.
+ *Cair no chão* : se a bola passar da raquete, ou seja, ficar mais baixa que ela, a bola desaparece, o jogador morre e a fase se reinicia com a bola, os blocos recuperados e a raquete em suas posições iniciais.

##### Blocos

+ *Morrer* : blocos são estáticos, até quando a bola colide com eles e eles desaparecem, somando pontos ao jogador. Se todos os blocos forem destruídos, a fase acaba e uma nova configuração de blocos se apresenta. Se o jogador morrer, eles retornam à sua configuração inicial naquela fase. 