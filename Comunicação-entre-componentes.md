Ao longo do desenvolvimento de um jogo, é bastante comum ter que fazer um componente se comunicar com um ou mais componentes. Existem diversas formas de estabelecer essa comunicação, cada uma com prós e contras que devem ser considerados quando de seu uso.

#### Variáveis públicas no `Inspector`

Dentro de um componente (que herda de `MonoBehavior`), quando se declara uma variável pública de algum tipo é possível estabelecer o seu valor através do `Inspector`. 

**Prós:** Essa é uma forma bastante prática e rápida de estabelecer uma conexão. Depois de preparada, chamar funções ou propriedades é simples e eficiente. Funciona para objetos que estão ou não na mesma hierarquia. 

**Contras:** Como essa conexão depende do Ìnspector`, ela depende do usuário não alterar as variáveis. Ela é bastante frágil e não existe nenhuma checagem para garantir essa conexão. 

#### `GetComponent<T>()` e derivados

Ao usar a função `T GetComponent<T>()` ou sua variante `T GetComponentInChildren<T>()`, você pode definir qual tipo de componente será recuperado. Essa operação percorre o objeto em que o componente está ou os seus objetos filhos (o caso do `GetComponentInChildren`) e retorna a primeira instância que encontrar do componente `T` em questão. Por isso, é importante não usar essa função dentro do `Update`. Exemplo de uso:

```csharp
void Start() {
    Rigidbody rb = GetComponent<Rigidbody>();
}

void FixedUpdate() {
    rb.AddForce(Vector3.up);
}
```

**Prós:** Depois de estabelecida a conexão, é rápida e eficiente. 

**Contras:** Depende da hierarquia de cada objeto. Não é editável no `Inspector`. Acopla os dois componentes de forma bastante forte, o que torna o código mais interdependente e menos flexível.

#### Mensagens

A Unity tem um sistema de mensagens que podem ser enviadas entre componentes e `GameObject`s. Cada mensagem é, na verdade, a chamada para uma função, que pode receber parâmetros opcionalmente. As principais funções relacionadas às mensagens são:

`void SendMessage("nomeFuncao")`. Envia uma mensagem para os componentes de um `GameObject`. Se algum deles tiver um componente com essa função, ela será executada.

`void BroadcastMessage("nomeFuncao")`. Envia uma mensagem para todos os filhos de um `GameObject`. Se algum deles tiver um componente com essa função, ela será executada.

`void SendMessageUpwards("nomeFuncao")`. Envia uma mensagem para os ancestrais (pai, avô, etc) de um `GameObject`. Se algum deles tiver um componente com essa função, ela será executada.

```csharp

// no componente que controla colisões
void OnCollisionEnter(){
    SendMessage("Colidiu");
}

// em outro script no mesmo GO, controlando animacao
void Colidiu () {
    anim.SetTrigger("Morreu");
}
```

`GameObject GameObject.Find("nomeGO")`

`GameObject[] FindGameObjectsWithTag("nomeTag")`