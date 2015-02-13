A Unity usa um mesmo sistema para constrolar animações tanto em 2D quanto em 3D. Ele foi feito principalmente pensando nas necessidade de animações 3D, com uma série de controles para criar interpolações, transições e facilitar a repetição de animações em modelos 3D. No entanto, o sistema de máquinas de estado e transições é  o mesmo para animações 2D.

### Animação e `Animation`s

Na Unity, animações são guardadas como um asset, ou seja, arquivo no disco, com informações sobre a animação de um objeto do jogo. Esses arquivos podem ser importados de programas externos (editores de imagem, editores de 3D) ou criados dentro da própria Unity usando a janela de `Animation`, como vimos na página sobre [[gráficos 2D]].

### `Animator Controller`: máquina de estados

Animações na Unity são controladas através da ideia de [**máquina de estados**](http://pt.wikipedia.org/wiki/M%C3%A1quina_de_estados_finitos). Esse modelo diz que a máquina só pode estar em um estado por vez, e pode transitar entre estados dependendo de algumas condições. Isso funciona bem para animações: a animação atual está sendo tocada, e para sair para outra, algo tem que acontecer, nem que seja apenas terminar a animação atual (`Exit time`). [Mais info sobre máquinas de estados na Unity aqui](http://docs.unity3d.com/Manual/StateMachineBasics.html).

O `Animator Controller` é a principal interface entre nossas configurações visuais no editor e na janela de `Animation` e o nosso código. Para acessar o controlador de animação, nós acessamos o componente `Animator` do nosso objeto.

```javascript
// para controlar animações, tem que acessar
// o componente Animator
var animator : Animator = GetComponent.<Animator>();

// muda o valor de um parâmtro do tipo booleano
animator.SetBool ("EstaNoAr", true);
```

Para saber mais, [aqui está um vídeo tutorial](http://unity3d.com/pt/learn/tutorials/modules/beginner/animation/animator-controller) sobre como o `Animator Controller` funciona. No caso, ele mostra animações 3D, mas a mesma lógica se aplica a animações 2D. [Aqui está outro exemplo mostrando como alterar parâmetros e estados](http://unity3d.com/pt/learn/tutorials/modules/beginner/animation/animator-scripting).

#### Estados

Cada estado representa uma animação, ou seja, está associado com um clipe de animação criado previamente. Um estado pode estar ativo ou não, e um dos estados da máquina será considerado o **padrão** (marcado com a cor laranja).

#### Transições

As transições controlam o que acontece quando os estados trocam. Tem funcionalidades que permitem definir as condições para que essa transição ocorra, através de comparações de parâmetros ou condições de saída. Essas condições podem ser bastante complexas ou simples variáveis booleanas. As transições também criam uma linha do tempo que interpola entre um estado e outro.

#### Parâmetros

Os parâmetros são variáveis, acessíveis através de código, que controlam como as transições vão acontecer.

[Mais info sobre parâmetros aqui](http://docs.unity3d.com/Manual/AnimationParameters.html).