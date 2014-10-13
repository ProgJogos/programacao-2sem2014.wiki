Nesta aula, vamos estudar **estruturas de repetição**, também chamadas de laços. 

## O poder da repetição

Como computadores são tremendamente rápidos, não cansam de realizar operações parecidas e têm boa memória, o uso de repetições fica bastante mais fácil. Repetições estão presentes em aplicações de todos tipos, desde o tratamneto de milhões de dados quanto ao cálculos repetitivos como fatoriais ou o [método de Monte Carlo](http://pt.wikipedia.org/wiki/M%C3%A9todo_de_Monte_Carlo).

Na linguagem C# trabalhamos com 4 tipos básicos de repetições, descritos em mais detalhes abaixo.

### Enquanto-faça (`while`) e faça-enquanto (`do - while`)

Estas estruturas de repetição são bastante úteis para momentos em que o número de vezes que a repetição vai acontecer é desconhecida ou muito imprevisível. A principal diferença entre as duas é o momento em que checam sua condição de repetição: `while` verifica antes de executar os comandos, enquanto que `do - while` executa os comandos pelo menos uma vez antes de checar a condição de repetição.

```c#
// exemplo de while
// escreve um numero para cada hora do dia (0-23)
int hora = 0;
while (hora < 24) {
    hora++;
    print (hora);
}

// exemplo de do-while
// game loop simples
bool gameOver = false;
do {
    TratarEntradas ();
    AtualizarMundo ();
    CriarSaidas ();
} while (!gameOver);

```

### `for`

Particularmente útil quando três informações são conhecidas: condições iniciais das variáveis de controle, condição para a repetição e a mudança que as variáveis de controle irão sofrer a cada passo da repetição. É a melhor forma de repetição para situações em que a quantidade de repetições é essencial, como na hora de percorrer um vetor de tamanho conhecido. Esta estrutura aplica a mudança definida nas variáveis de controle automaticamente.

```c#
// escreve os numeros de 0 a 99
for (var contador = 0; contador < 100; contador++) {
    print (contador);
}

// escreve os numeros de 10 a 0
for (var r = 10; r >= 0; r--) {
    print (r);
}
```

### `foreach`

Esta estrutura poderia ser traduzida como um "para cada-faça". É bastante parecida com um `for`, mas mais específica: realiza o conjunto de operações definidas para cada elemento de uma coleção, como uma lista, vetor ou string.

```c#
List<string> nomeAlunos;

foreach (string aluno in nomeAlunos) {
    if (aluno.Length > 8) {
        print ("Voce tem um nome comprido.");
    }
}
```

## Referências

> Gibson, Jeremy. **Introduction to Game Design, Prototyping, and Development: From Concept to Playable Game with Unity and C#**. Pearson Education. Capítulo 21.
