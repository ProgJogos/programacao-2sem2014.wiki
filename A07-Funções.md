Nesta aula, vamos trabalhar o conceito e a prática de funções. Vamos aprender também sobre [parâmetros](#parâmetros), [sobrecargas](#sobrecarga) e [encapsulamento](#encapsulamento).

## Funções

Também conhecidas por **métodos**, são, basicamente, blocos de código com um nome e algumas funcionalidades extra, criadas com o objetivo de incentivar maior organização e reutilização de código. Ao invés de ter que reescrever uma série de comandos toda vez que forem necessários em partes diferentes de um programa, com funções é possível definir essas instruções apenas uma vez. Quando for necessário executá-las, a execução pode ser feita a partir dessa primeira definição (*chamar uma função*).

### Declaração

A criação de uma função precisa de 4 informações: o *tipo de retorno*, o *nome da função* (sempre com a primeira letra de cada palavra em maiúscula), a *lista de parâmetros* e depois o seu *bloco de código*.

```c#
// tipo nome (parametros)
void OlaMundo ()
{
  print("ola mundo");
}

int SomarUm (int numero)
{
  return numero + 1;
}
```

### Execução (*chamar uma função*)

Dentro de outra função ou trecho do código, uma função pode ser executada com a sintaxe abaixo.

```c#
OlaMundo(); // "ola mundo"

SomarUm(7); // 8
```

### Tipo de retorno

Assim como uma função matemática, funções podem retornar valores. Esses valores podem ser de qualquer tipo, o que é definido no cabeçalho da função quando de sua declaração. Quando um tipo é definido, torna-se obrigatório retornar (usando a palavra-chave `return`) algum valor na função. A palavra-chave `void` indica que nenhum valor será devolvido, então a obrigação de retornar algum valor é retirada. É importante lembrar que assim que `return` é executado, o fluxo sai da função: nada abaixo desse comando será executado.

```c#
// void não precisa de return, mas pode ter
void Descrever ()
{
  if(temperatura > 20)
  {
    print("o dia estava quente");
  }
  else
  {
    print("o dia estava frio");
  }
}

// é obrigatório retornar um Vector3
Vector3 Mover (float x, float y, float z)
{
  Vector3 posicao = transform.position;
  posicao += new Vector3(x, y, z);
  return posicao;
  print("essa linha nunca será executada");
}
```

### Parâmetros

Funções podem receber informações para processar no momento de sua execução. Essas informações são chamadas de **parâmetros**, e podem ser de qualquer tipo. Elas são previstas na declaração da função, dentro dos parênteses após o nome da função. Elas existem como variáveis dentro da função, com o valor que for passado a elas no momento de sua execução.

```c#
void Escrever (string texto)
{
  print(texto);
}
//...
Escrever("mesa");
// o parametro texto vai valer "mesa" quando 
// o fluxo entrar na função Escrever
```

Uma função pode ter nenhum, um ou múltiplos parâmetros, só depende da definição quando de sua declaração. O `C#` permite parâmetros *opcionais* (um valor padrão será suado se o parâmetro for omitida na execução) e *flexíveis* (os valores da execução serão transformados em um array do tipo em questão). Veja os exemplos abaixo.

```c#
// exemplo de parâmetro opcional
void Escrever (string texto = "ola mundo")
{
  print(texto);
}
//...
Escrever("oi"); // "oi"
Escrever(); // "ola mundo"

// exemplo de parametro flexivel
int Somar (params int[] fatores)
{
  int soma = 0;
  foreach (int num in fatores)
  {
    soma += num;
  }
  return soma;
}
```

### Encapsulamento

Uma outra característica importante de funções e que está relacionada a criar uma melhor organziação de código é o encapsulamento. Segundo esse conceito, uma função pode criar variáveis que só existem dentro dela: assim que o fluxo de execução sai dela essas variáveis deixam de existir e o endereço de memória que ocupam é liberado. Com isso, podemos criar quantas variáveis precisarmos sem nos preocupar com seu uso indevido em outros trechos de código.

```c#
void Calculo (float a, float b)
{
  print (a * b + 2 - (a *b) + a);
}

a += 2; 
// erro: 'a' nunca foi definido,
// pois só existe dentrod a função Calculo
```

### Sobrecarga

A sobrecarga permite criar variações de uma função, ao declarar várias funções com o mesmo nome mas tipos de retorno e listas de parâmetros diferentes. Com isso, pode-se dar mais flexibilidade ao código ao mesmo tempo que mantém o significado dos nomes de função relevante.

```c#
int Somar (int a, int b)
{
  return a + b;
}

float Somar (float a, float b)
{
  return a + b;
}

int Somar (params int[] fatores)
{
  int soma = 0;
  foreach (int numero in fatores)
  {
    soma += numero;
  }
  return soma;
}
```

## Saiba mais

> Gibson, Jeremy. **Introduction to Game Design, Prototyping, and Development: From Concept to Playable Game with Unity and C#**. Pearson Education. Capítulo 23.

+ Docs: [Métodos](http://msdn.microsoft.com/pt-br/library/ms173114.aspx)
+ Vídeo: [Funções e variáveis (EN)](http://unity3d.com/learn/tutorials/modules/beginner/scripting/variables-and-functions)
