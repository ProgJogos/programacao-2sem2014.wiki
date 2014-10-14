Os exercícios abaixo devem ser feitos em C#, de forma que sejam executados com sucesso dentro do editor da Unity. Os scripts criados devem estar anexados à *MainCamera* de sua respectiva cena, com um script por cena. 

A entrega da resolução dos exercícios é **obrigatória** e vale pontos para a parte de avaliação continuada da disciplina. Esta atividade é **individual**.

#### Instruções de entrega

1. Preparar **um arquivo .zip contendo um projeto da Unity com uma cena para cada exercício**. As cenas devem ser nomeadas: *Cena_Ex1*, *Cena_Ex2* e assim sucessivamente. 
2. Nomear o arquivo da seguinte maneira: **NOME DO ALUNO_TURMA_NAC1.zip**. Ex. *Enric Llagostera_2C_NAC1.zip*
3. Enviar o arquivo como anexo para o email [profenric.llagostera@fiap.com.br](mailto:profenric.llagostera@fiap.com.br);

#### Prazo para entrega

Domingo, dia 19/10, às 18h00.

---

### Exercício 1

Crie um script que leia o valor de duas variáveis numéricas (float) através do Inspector, some os dois e exiba o resultado no console apenas quando o resultado for maior ou igual a 200.
(Coloque o código dentro da função-evento Start).

### Exercício 2

Para fazer um jogo de RPG, vamos precisar calcular probabilidades e simular a rolagem de dados. Crie um script em que o usuário defina o número de faces de um dado (int) e calcule a rolagem de um dado com esse número de faces. Use a função abaixo para o cálculo: `Random.Range (valor_min, valor_max);`
(Coloque o código dentro da função-evento Start).

### Exercício 3

Crie um script que leia o nome e sobrenome do usuário e exiba o nome completo em uma linha no console apenas quando uma variável lógica `mostrarNome` for verdadeira. Use concatenação (+) de textos. Se `mostrarNome` for falsa, escreva apenas o sobrenome.
(Coloque o código dentro da função-evento Update).

### Exercício 4

Crie um script que em que uma variável inteira `hora` seja incrementada de uma unidade a cada 10 segundos e volte a ser 0 quando alcançar o valor 24. Quando completar um ciclo, incremente uma variável `dias` e escreva o número de dias que se passaram no console.
(Coloque o código dentro da função-evento Update).

### Exercício 5

Crie um script que lê o placar de uma partida entre time A e time B. Depois, escreva no console qual dos três resultados possíveis aconteceu: vitória do time A, vitória do time B ou empate. Se o empate teve mais de 3 pontos para cada lado, escreva que foi “um empate emocionante”.
(Coloque o código dentro da função-evento Start).