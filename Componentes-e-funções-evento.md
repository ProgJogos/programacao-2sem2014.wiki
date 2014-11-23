Um componente é definido por um script. Mais detalhes sobre essa relação estão [aqui](http://docs.unity3d.com/Manual/ControllingGameObjectsComponents.html). Basicamente, um script que cria um componente deriva (extende) uma classe padrão chamada [`MonoBehaviour`](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html), que contém uma espécie de planta baixa para controlar um componente compatível com a engine (e o editor).

Algumas das utilidades do `MonoBehaviour` que extendemos consistem em:

1. Controlar a relação entre nossas funções o fluxo de execução da engine;
2. Controlar o ligamento / desligamento de objetos e componentes;
3. Permitir o acesso a outros componentes de um objeto e outros objetos;
4. Otimização e integração com o inspetor visual;

Saiba mais [nesta página do manual oficial](http://docs.unity3d.com/Manual/ControllingGameObjectsComponents.html).

### Acessando outros componentes

```
function Start () {
    var rb = GetComponent.<Rigidbody>();
}
```

Cria uma referência, na variável `rb`, de um componente `Rigidbody` atrelado ao mesmo objeto que o script acima.

### Acessando outros objetos

Existem diversas formas de acessar um objeto externo a partir de um script. A primeira é através da passagem de uma variável que é um `GameObject` e que é configurada no editor visual. Isso significa que o objeto já tem de existir previamente na cena ou projeto.

```
// dentro do script Enemy

public GameObject player;
```

O cõdigo acima gera o seguinte campo no inspetor: 

![](http://docs.unity3d.com/uploads/Main/GameObjectPublicVar.png)

Outra forma de alcançar esse acesso é tornar objetos filhos de outro objeto na hierarquia e acessar esses objetos-filho através de da função `transform.Find` do objeto.

```
transform.Find("Gun");
```

Finalmente, você pode buscar na cenainteira por objetos que tenham um nome ou tag em particular.

```
GameObject.Find("Bob"); // por nome
GameObject.FindWithTag("Enemy"); // por tag
```

## Funções-evento

Controle de fluxo de execução do seu jogo existe ao se encaixar no da engine. Isso acontece através de [funções de eventos](http://docs.unity3d.com/Manual/EventFunctions.html) (ou "mensagens" ou "ganchos"). Estes eventos são previstos pela engine e alguns valem para `GameOject`s ou componentes no geral, enquanto outros outros dependem da existência no objeto em questão de componentes específicos. Por exemplo, para poder acessar a mensagem / ganho `OnCollisionEnter`, é preciso que o objeto onde o script está tenha um componente do tipo `Collider`.

Na prática, usamos as funções-evento da seguinte maneira: em nosso código, escolhemos alguma dessas funções de eventos e a implementamos, usando exatamente o nome previsto na documentação. Por exemplo, em nosso script `MoveObjeto`, utilizamos a função-evento `Update`, que é chamada a cada frame do jogo.

```
// dentro do script MoveObjeto

function Update () {
    transform.position.x += velocidade * Time.deltaTime;
}
```

A função que declaramos com o nome de `Update` será chamada no momento previsto pelo controle de fluxo do jogo, ou seja, todo frame. Algumas das principais funções-evento que vamos utilizar estão listadas abaixo, segundo sua ordem geral de execução.

### Diagrama de execução

![Diagrama de execução das funções-evento da Unity](http://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg)