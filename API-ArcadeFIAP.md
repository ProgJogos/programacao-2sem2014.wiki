Aqui está a documentação da API do Arcade, ou seja, as funções que devem ser usadas para acessar funcionalidades específicas da máquina.

## Fluxo de jogo

As funções abaixo são chamadas em momentos específicos do jogo.

#### `void ComecarJogo()`




## Input

Série de funções e valores para interagir com os controles do arcade. É obrigatório usar essas funções para o input dos jogos. Cada input tem uma alternativa no teclado, listadas abaixo.

##### Jogador 1

- Direcional para cima (W)
- Direcional para esquerda (A)
- Direcional para baixo (S)
- Direcional para direita (D)
- Acao1 (Z)
- Acao2 (X)
- START (1)
- MENU (2)

##### Jogador 2

- Direcional para cima (Cima)
- Direcional para esquerda (Esquerda)
- Direcional para baixo (Baixo)
- Direcional para direita (Direita)
- Acao1 (K)
- Acao2 (L)
- START (I)
- MENU (O)

#### `enum EBotao`

Esse enum é usado como parâmetro para receber informações sobre cada um dos botões do arcade.

- `ACAO1`
- `ACAO2`
- `START`
- `MENU`

#### `enum EEixo`

Esse enum é usado para receber informações sobre o movimento direcional do jogador.

- `VERTICAL`
- `HORIZONTAL`

#### `bool ApertouBotao (int jogador, EBotao botao)`

Retorna `true` quando o botão foi pressionado **neste** frame. Parecido com `Input.GetButtonDown`.

#### `bool SoltouBotao (int jogador, EBotao botao)`

Retorna `true` quando o botão foi solto **neste** frame. Parecido com `Input.GetButtonUp`.

#### `bool BotaoApertado (int jogador, EBotao botao)`

Retorna `true` quando o botão está pressionado. Parecido com `Input.GetButton`.

#### `float Eixo (int jogador, EEixo eixo)`

Devolve o valor -1 a 1 relativo ao eixo direcional do jogador desejado.