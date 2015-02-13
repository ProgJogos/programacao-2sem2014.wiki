Aqui está a documentação da API do Arcade, ou seja, as funções que devem ser usadas para acessar funcionalidades específicas da máquina.

## Fluxo de jogo

A definir.

## Input

#### `enum EBotao`

- ACAO1
- ACAO2
- START
- MENU

#### `bool ApertouBotao (int jogador, EBotao botao)`

Retorna `true` quando o botão foi pressionado **neste** frame. Parecido com `Input.GetButtonDown`.

#### `bool SoltouBotao (int jogador, EBotao botao)`

Retorna `true` quando o botão foi solto **neste** frame. Parecido com `Input.GetButtonUp`.

#### `bool BotaoApertado (int jogador, EBotao botao)`

Retorna `true` quando o botão está pressionado. Parecido com `Input.GetButton`.

#### `Direcional (int jogador, EDirecao direcao)`

Devolve o valor -1 a 1 relativo ao eixo direcional do jogador desejado.