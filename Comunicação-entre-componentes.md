Ao longo do desenvolvimento de um jogo, é bastante comum ter que fazer um componente se comunicar com um ou mais componentes. Existem diversas formas de estabelecer essa comunicação, cada uma com prós e contras que devem ser considerados quando de seu uso.

### Variáveis públicas no Inspector

Dentro de um componente (que herda de `MonoBehavior`), quando se declara uma variável pública de algum tipo é possível estabelecer o seu valor através do `Inspector`. **Prós:** Essa é uma forma bastante prática e rápida de estabelecer uma conexão. Depois de preparada, chamar funções ou propriedades é simples e eficiente. **Contras:** Como essa conexão depende do Ìnspector`, ela depende do usuário não alterar as variáveis. Ela é bastante frágil e não existe nenhuma checagem para garantir essa conexão.

`Tipo GetComponent<Tipo>()`

`Tipo GetComponentInChildren<Tipo>()`

`void SendMessage("nomeFuncao")`

`void BroadCastMessage("nomeFuncao")`

`void SendMessageUpwards("nomeFuncao")`

`GameObject GameObject.Find("nomeGO")`

`GameObject[] FindGameObjectsWithTag("nomeTag")`