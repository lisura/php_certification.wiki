# PHP BASICS


* [Introdução](./1---PHP-BASICS##introdu%C3%A7%C3%A3o)
* [Syntax](./1---PHP-BASICS#syntax)
* [Operadores](./1---PHP-BASICS#operadores)
* [Variáveis](./1---PHP-BASICS#vari%C3%A1veis)
* [Estruturas de Controle](./1---PHP-BASICS#estruturas-de-controle)
* [Construtor de Linguagem](./1---PHP-BASICS#construtor-de-linguagem)
* [Constantes](./1---PHP-BASICS#constantes)
* [Extensões](./1---PHP-BASICS#exten%C3%A7%C3%B5es)
* [Configurações](./1---PHP-BASICS#configura%C3%A7%C3%B5es)
* [Performance](./1---PHP-BASICS#performance)


***



## Introdução

### O que é o PHP?

O PHP (um acrônimo recursivo para PHP: Hypertext Preprocessor) é uma linguagem de script open source de uso geral, muito utilizada, e especialmente adequada para o desenvolvimento web e que pode ser embutida dentro do HTML. 

### O que o PHP pode fazer?

* Scripts do lado do servidor para prover págians WEB;
* Scripts de Gestão de Servidor como: Crons e Gestão de manutenção;
* Aplicações Desktop com  Extenções como [PHP-GTK](http://gtk.php.net/)

### Um pouco da História

* Criado inicialment por **Rasmus Lerdof** para acompanhar o número de visitantes em seu site;

* Exemplo de código do antigo php/fi 0.XXX criado em 1994

```php
<!--include /text/header.html-->

<!--getenv HTTP_USER_AGENT-->
<!--ifsubstr $exec_result Mozilla-->
  Hey, you are using Netscape!<p>
<!--endif-->

<!--sql database select * from table where user='$username'-->
<!--ifless $numentries 1-->
  Sorry, that record does not exist<p>
<!--endif exit-->
  Welcome <!--$user-->!<p>
  You have <!--$index:0--> credits left in your account.<p>

<!--include /text/footer.html-->
```
* Em 1997 e 1998, PHP/FI teve o apoio de milhares de usuários ao redor do mundo. Uma pesquisa Netcraft de Maio de 1998, indicou que cerca de 60.000 domínios relataram ter cabeçalhos contendo "PHP"

* PHP 3.0 foi a primeira versão que se assemelha com o PHP como existe hoje. PHP/FI se encontrava ainda ineficiente e não tinha recursos que precisava para prover uma aplicação eCommerce que estavam desenvolvendo para um projeto da Universidade, **Andi Gutmans** e **Zeev Suraski** de **Tel Aviv**, **Israel**, começaram outra completa reescrita do interpretador em 1997 Junto com **Rasmus Lerdof**.

* Um recurso chave foi introduzido no PHP 3.0 incluindo o suporte a programação orientada a objeto

* Em junho de 1998, com muitos novos desenvolvedores ao redor do mundo unindo esforços, PHP 3.0 foi anunciado pelo novo time de desenvolvimento do PHP como o sucessor oficial para o PHP/FI 2.0. O PHP 3.0 chegou, prontamente foi instalado em 70.000 domínios em todo mundo, em seu pico, PHP 3.0 foi instalado em aproximadamente 10% dos servidores web da internet. 

* Logo após o PHP 3.0 ter sido oficialmente lançado, **Zeev Suraski** e **Andi Gutmans** começaram a trabalhar em uma reescrita do core do PHP. O novo motor, chamado '**Zend Engine**' (composto pelos primeiros nome, **Ze**ev e A**nd**i), alcançou os objetivos do projeto com sucesso, e foi introduzido em meados de 1999. O PHP 4.0 baseado neste motor, e uma variedade de novos recursos adicionais, foi oficialmente lançado em Maio de 2000.

* O PHP 5 foi lançado em Julho de 2004 após um longo desenvolvimento e vários pré-lançamentos. Principalmente impulsionado pelo seu core o Zend Engine 2.0 

Para Referência e mais detalhes vide [Link](http://php.net/manual/pt_BR/history.php.php)

## Syntax

### Tags

As Tags PHP são usada para identificar os pontos onde o interpretador do código deve atuar.
Em um script php puro, é fortemente recomendado o não fechamento da TAG ao final do arquivo evitando assim o acululo de caracteres na saida do **BUFFER** de impressão.

Exemplos de tags:

**Tags padrão**
```php
<?php echo 'Olá mundo'; ?>
```

**Shot Tags**
```php
<?= 'Olá mundo'; ?>
```
> A Short Tag vem ativa por padrão em PHP >= 5.4 independendo de configurações no php.ini

**ASP Tags**
```php
<%= 'Olá mundo'; %>
```

**Script Tags**
```php
<script language="php"> echo 'Olá mundo'; </script>
```

> **ATENÇÂO**:
> **ASP tags** e **Script Tags** Estão discontinuadas no PHP > 7.0

Exercício : [LINK](https://github.com/lisura/php_certification/tree/master/Questoes/PHP_BASICO/Syntax#teste-de-syntax)

Para Referência e mais detalhes vide [Link](http://php.net/manual/pt_BR/language.basic-syntax.phpmode.php)

## Operadores

Um operador é algo que recebe um ou mais valores (ou expressões, no jargão de programação) e que devolve outro valor (e por isso os próprios construtores se tormam expressões). 

Referência: [LINK](http://php.net/manual/en/language.operators.php)

### Precedência de Operadores

* A precedência de um operador especifica quem tem mais prioridade quando há duas delas juntas. Por exemplo, na expressão **1 + 5 * 3**, a resposta é **16** e não **18** porque o operador de multiplicação ("*") tem prioridade de precedência que o operador de adição ("+"). Parênteses podem ser utilizados para forçar a precedência, se necessário. Assim, (1 + 5) * 3 é avaliado como 18.

* Quando operadores tem precedência igual a associatividade decide como os operadores são agrupados. Por exemplo "-" é associado à esquerda, de forma que 1 - 2 - 3 é agrupado como (1 - 2) - 3 e resulta em -4. "=" por outro lado associa para a direita, de forma que $a = $b = $c é agrupado como $a = ($b = $c).

* Operadores de igual precedência sem associatividade não podem ser utilizados uns próximos aos outros. Por exemplo 1 < 2 > 1 é ilegal no PHP. A expressão 1 <= 1 == 1 por outro lado é válida, porque o operador == tem menor precedência que o operador <=.

* O uso de parenteses, embora não estritamente necessário, pode melhorar a leitura do código ao deixar o agrupamento explícito em vez de depender da associatividade e precedências implícitos. 

**Precedência dos operadores**

|Associação            |Operadores                    |Informação Adicional      |
|----------------------|------------------------------|--------------------------|
|não associativo       |clone new                     |clone e new               |
|esquerda              |[                             |array()                   |
|direita               |**                            |aritmética                |
|direita               |++ -- ~ (int) (float) (string) (array) (object) (bool) @|types e incremento/decremento|
|não associativo       |instanceof                    |tipos                     |
|direita               |!                             |lógicos                   |
|esquerda              |* / %                         |aritmética                |
|esquerda              |+ - .                         |aritmética e string       |
|esquerda              |<< >>                         |bits                      |
|não associativo       |< <= > >=                     |comparação                |
|não associativo       |== != === !== <> <=>          |comparação                |
|esquerda              |&                             |bits e referências        |
|esquerda              |^                             |bits                      |
|esquerda              |\|                            |bits                      |
|esquerda              |&&                            |lógicos                   |
|esquerda              |\|\|                          |lógicos                   |
|direita               |??                            |comparação                |
|esquerda              |? :                           |ternário                  |
|direita               |= += -= *= **= /= .= %= &= |= ^= <<= >>=|atribuição      |
|esquerda              |and                           |lógicos                   |
|esquerda              |xor                           |lógicos                   |
|esquerda              |or                            |lógicos                   |

> **ATENCÂO**: A tabela mostra a precedência dos operadores, com a maior precedência no começo.
> Operadores com a mesma precedência estão na mesma linha, nesses casos a associatividade deles decidirá qual ordem  > eles serão avaliados.

> ATENÇÂO:  No Exemplo provamos que a precedência de operadores aritméticos é da
> ordem dada de acordo com a expressão.

Exemplo: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_precedencia.php)

### Operadores Aritméticos

Lembra-se da aritmética básica da escola? Estes operadores funcionam exatamente como aqueles.

**Operadores Aritméticos**

|Exemplo        |Nome              |Resultado               | 
|---------------|------------------|------------------------| 
|-$a            |Negação           |Oposto de $a.           |
|$a + $b        |Adição            |Soma de $a e $b.        |
|$a - $b        |Subtração         |Diferença entre $a e $b.|
|$a * $b        |Multiplicação     |Produto de $a e $b.     |
|$a / $b        |Divisão           |Quociente de $a e $b.   |
|$a % $b        |Módulo            |Resto de $a dividido por $b.|
|$a ** $b       |Exponencial       |Resultado de $a elevado a $b. Introduzido no PHP 5.6.|

O operador de divisão ("/") sempre retorna um valor com ponto flutuante, a não ser que os dois operandos sejam inteiros (ou strings que são convertidas para inteiros) e números inteiramente divisíveis, nesse caso um inteiro é retornado.

Operandos de módulo são convertidos para inteiros (removendo a parte decimal) antes do processamento.

O resultado do operador de módulo % tem o mesmo sinal do dividendo — ou seja, o resultado de $a % $b terá o mesmo sinal de $a.

Exemplos: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_aritimeticos.php)

```php
$a = 5
$b = 3
echo (-$a). PHP_EOL;
echo ($a + $b). PHP_EOL;
echo ($a - $b). PHP_EOL;
echo ($a * $b). PHP_EOL;
echo ($a / $b). PHP_EOL;
echo ($a % 2). PHP_EOL;
echo ($a ** $b). PHP_EOL;
```

### Operadores de Atribuição

O operador de atribuição é representado pelo '='(Igual). Não devemos encara-lo como um igualador de valores e sim como um atribuidor do valor da esquerda com o valor da direira.

```php
$a = ($b = 4) + 5; // $a é igual a 9 agora e $b foi definido como 4.
```

Exemplo: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_atribuicao.php)

### Operadores bit a bit (bitwise)

Operadores bit-a-bit permitem a avaliação e modificação de bits específicos em um tipo inteiro. 

**Operadores Bit-a-bit**

|Exemplo        |Nome                    |Resultado                                                               |
|---------------|------------------------|------------------------------------------------------------------------|
|$a & $b        |E (AND)                 |Os bits que estão ativos tanto em $a quanto em $b são ativados.         |
|$a \| $b        |OU (OR inclusivo)       |Os bits que estão ativos em $a ou em $b são ativados.                   |
|$a ^ $b        |XOR (OR exclusivo)      |Os bits que estão ativos em $a ou em $b, mas não em ambos, são ativados.|
|~ $a           |NÃO (NOT)               |Os bits que estão ativos em $a não são ativados, e vice-versa.          |
|$a << $b       |Deslocamento à esquerda |Desloca os bits de $a $b passos para a esquerda (cada passo significa   multiplica por dois")|
|$a >> $b       |Deslocamento à direita  |Desloca os bits de $a $b passos para a direita (cada passo significa "divide por dois")|

> Utilize parenteses para garantir a precedência desejada. Por exemplo $a & $b == true avalia primeiro a equivalência > e depois a operação de bits, enquanto que ($a & $b) == true avalia primeiro a operação de bits e só depois a equivalência.

Exemplo 1: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_bit_a_bit_1.php)
Exemplo 2: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_bit_a_bit_2.php)

### Operadores de Comparação

Operadores de comparação, como os seus nomes implicam, permitem que você compare dois valores.

**Operadores de comparação**

|Exemplo         |Nome               |Resultado                                                              |
|----------------|-------------------|-----------------------------------------------------------------------|
|$a == $b        |Igual              |Verdadeiro (TRUE) se $a é igual a $b.                                  |
|$a === $b       |Idêntico           |Verdadeiro (TRUE) se $a é igual a $b, e eles são do mesmo tipo.        |
|$a != $b        |Diferente          |Verdadeiro se $a não é igual a $b.                                     |
|$a <> $b        |Diferente          |Verdadeiro se $a não é igual a $b.                                     |
|$a !== $b       |Não idêntico       |Verdadeiro de $a não é igual a $b, ou eles não são do mesmo tipo (introduzido no PHP4).|
|$a < $b         |Menor que          |Verdadeiro se $a é estritamente menor que $b.                          |
|$a > $b         |Maior que          |Verdadeiro se $a é estritamente maior que $b.                          |
|$a <= $b        |Menor ou igual     |Verdadeiro se $a é menor ou igual a $b.                                |
|$a >= $b        |Maior ou igual     |Verdadeiro se $a é maior ou igual a $b.                                |
|$a <=> $b       |Spaceship (nave espacial)|**_Um integer menor que, igual a ou maior que zero quando $a é, respectivamente, menor que, igual a ou maior que $b. Disponível a partir do PHP 7._**|
|$a ?? $b ?? $c  |Null coalescing    |**_O primeiro operando da esquerda para direita que exista e não for NULL. Retorna NULL se nenhum valor estiver definifo ou se todos nulos NULL. Disponível desde o PHP 7._**|

**Operador Ternário**
Outro operador condicional é o operador "?:" (ou ternário). 

**Exemplo:**
```php
$action = (empty($_POST['action'])) ? 'default' : $_POST['action'];

// Em oposição ao IF abaixo

if (empty($_POST['action'])) {
    $action = 'default';
} else {
    $action = $_POST['action'];
}
```

### Operadores de controle de erro

 O PHP suporta um operador de controle de erro: o sinal 'arroba' (@). Quando ele precede uma expressão em PHP, qualquer mensagem de erro que possa ser gerada por aquela expressão será ignorada.

Se você configurar uma função personalizada de manipulação de erros com set_error_handler() ela será chamada, mas esta função personalizada pode (e deve) chamar error_reporting() que irá retornar 0 quando o erro disparado tiver sido precedido por uma @.

Se o recurso track_errors estiver habilitado, qualquer mensagem de erro gerada pela expressão será gravada na variável $php_errormsg. Esta variável será sobrescrita em cada erro, assim verifique-a constantemente se você quiser usá-la. 

Exemplo: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_de_controle_de_erro.php)

### Operadores de Execução

O PHP suporta um operador de execução: acentos graves (``). Note que não são aspas simples! O PHP tentará executar o conteúdo dentro dos acentos graves como um comando do shell; a saída será retornada (isto é, ela não será simplesmente mostrada na tela; ela pode ser atribuída a uma variável). A utilização do operador acento grave é idêntica a da função shell_exec(). 

```php
$output = `ls -al`;
echo "<pre>$output</pre>";
```

> **ATENCAO**:
> O operador de execução fica desabilitado quando "safe mode está ativo ou shell_exec() está desabilitado. 
> **OBS**: safe_mode está descontinuado no PHP > 5.4

### Operadores de Incremento/Decremento

O PHP suporta operadores de pré e pós-incremento e decremento no estilo C. 

> **ATENÇÂO**: Os operadores incremento/decremento afetam apenas números e strings. Arrays, objetos e recursos não são afetados. Decrementar NULL não gera efeitos, mas incrementar resulta em 1. 

**Operadores de Incremento/Decremento**

|Exemplo         |Nome             |Efeito                                                   |
|----------------|-----------------|---------------------------------------------------------|
|++$a            |Pré-incremento   |Incrementa $a em um, e então retorna $a.                 |
|$a++            |Pós-incremento   |Retorna $a, e então incrementa $a em um.                 |
|--$a            |Pré-decremento   |Decrementa $a em um, e então retorna $a.                 |
|$a--            |Pós-decremento   |Retorna $a, e então decrementa $a em um.                 |

Exemplo : [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_de_incremento_decremento.php)

### Operadores Lógicos

|Exemplo        |Nome    |Resultado                                                   |
|---------------|--------|------------------------------------------------------------|
|$a and $b      |E       |Verdadeiro (TRUE) se tanto $a quanto $b são verdadeiros.    |
|$a or $b       |OU      |Verdadeiro se $a ou $b são verdadeiros.                     |
|$a xor $b      |XOR     |Verdadeiro se $a ou $b são verdadeiros, mas não ambos.      |
|! $a           |NÃO 	 |Verdadeiro se $a não é verdadeiro.                          |
|$a && $b       |E       |Verdadeiro se tanto $a quanto $b são verdadeiros.           |
|$a \|\| $b     |OU 	 |Verdadeiro se $a ou $b são verdadeiros.                     |

> ATENÇÂO: A razão para as duas variantes dos operandos "and" e "or" é que eles operam com precedências diferentes.

### Operadores de String

Há dois operadores de string. O primeiro é o operador de concatenação ('.'), que retorna a concatenação dos seus argumentos direito e esquerdo. O segundo é o operador de atribuição de concatenação ('.='), que acrescenta o argumento do lado direito no argumento do lado esquerdo. 

```php
$a = 'Olá ';
$b = $a . 'mundo!'; // agora $b contém 'Olá mundo!'

$a = 'Olá ';
$a .= 'mundo!';     // agora $a contém 'Olá mundo!'
```

### Operadores de Arrays

|Exemplo        |Nome            |Resultado                                                                      |
|---------------|----------------|-------------------------------------------------------------------------------|
|$a + $b        |União           |União de $a e $b.                                                              |
|$a == $b       |Igualdade       |TRUE se $a e $b tem os mesmos pares de chave/valor.                            |
|$a === $b      |Identidade      |TRUE se $a e $b tem os mesmos pares de chave/valor na mesma ordem e do mesmo tipo.|
|$a != $b       |Desigualdade    |TRUE se $a não é igual a $b.                                                   |
|$a <> $b       |Desigualdade    |TRUE se $a não é igual a $b.                                                   |
|$a !== $b      |Não identidade  |TRUE se $a não é identico a $b.                                                |

Exemplo: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Operadores/operadores_de_arrays.php)

###  Operadores de Tipo

**instanceof** é usado para determinar se um variável do PHP é uma objeto instânciado de uma certa classe:


```php
class MyClass
{
}

class NotMyClass
{
}
$a = new MyClass;

var_dump($a instanceof MyClass);   // true
var_dump($a instanceof NotMyClass);// false
```

**instanceof** pode também ser usado para determinar se uma variável é um objeto instânciado de uma classe que herda de uma classe pai:

```php
class MyClass
{
}

$a = new MyClass;
var_dump(!($a instanceof stdClass)); // TRUE
```

Por fim, **instanceof** pode também ser usado para determinar se uma variável é um objeto instânciado de uma classe que implementa uma interface: 

```php
interface MyInterface
{
}

class MyClass implements MyInterface
{
}

$a = new MyClass;

var_dump($a instanceof MyClass);     // true
var_dump($a instanceof MyInterface); // true
```

## Variáveis

As variáveis no PHP são representadas por um cifrão ($) seguido pelo nome da variável. Os nomes de variável são case-sensitive.

Nomes de variável seguem as mesmas regras como outros rótulos no PHP. Um nome de variável válido inicia-se com uma letra ou sublinhado, seguido de qualquer número de letras, números ou sublinhados. 

Por padrão, as variáveis são sempre atribuídas por valor. Isto significa que ao atribuir uma expressão a uma variável, o valor da expressão original é copiado integralmente para a variável de destino. Isto significa também que, após atribuir o valor de uma variável a outra, a alteração de uma destas variáveis não afetará a outra. Para maiores informações sobre este tipo de atribuição, veja o capítulo em [Expressões](http://php.net/manual/pt_BR/language.expressions.php).

Exemplo:
```php
$a = 5;
$b = $a;
$a = 6;
echo "$a , $b ".PHP_EOL; // Saida: 6 , 5
```

O PHP também oferece um outro meio de atribuir valores a variáveis: atribuição por referência. Isto significa que a nova variável simplesmente referencia (em outras palavras, "torna-se um apelido para" ou "aponta para") a variável original. Alterações na nova variável afetam a original, e vice versa.

Para atribuir por referência, simplesmente adicione um e-comercial (&) na frente do nome da variável que estiver sendo atribuída (variável de origem) Por exemplo, o trecho de código abaixo imprime '6' duas vezes:

```php
$a = 5;
$b = &$a;
$a = 6
echo "$a , $b ".PHP_EOL; // Saida: 6 , 6
```

> **ATENÇÂO:** Uma observação importante a se fazer, é que somente variáveis nomeadas podem ser atribuídas por referência.

```php
$foo = 25;
$bar = &$foo;      // Esta atribuição é válida.
$bar = &(24 * 7);  // Inválido; referencia uma expressão sem nome.

function test()
{
   return 25;
}

$bar = &test();    // Inválido.
```

> **DICA:** Não é necessário inicializar variáveis no PHP, contudo é uma ótima prática. 

Variáveis não inicializadas tem um valor padrão de tipo dependendo do contexto no qual são usadas - padrão de booleanos é FALSE, de inteiros e ponto-flutuantes é zero, strings (por exemplo, se utilizados em echo), são definidas como vazia e arrays tornam-se um array vazio.

Confiar no valor padrão de uma variável não inicializada é problemático no caso de incluir um arquivo em outro que usa uma variável de mesmo nome. E também um dos maiores riscos de segurança com register_globals habilitada. Erros de nível E_NOTICE serão emitidos no caso de ter variáveis não inicializadas, contudo não no caso de adicionar elementos a um array não inicializado. O construtor da linguagem isset() pode ser usado para detectar se uma variável não foi inicializada.

Referência: [LINK](http://php.net/manual/pt_BR/language.variables.php)

### Variáveis Pré-definidas

O PHP oferece um grande número de variáveis pré-definidas para qualquer script que execute. Muitas destas variáveis, entretanto, não podem ser completamente documentadas pois dependem do servidor que está sendo executado, a versão e configuração deste servidor e outros fatores. Algumas destas variáveis não estarão disponíveis quando o PHP for executado em linha de comando. 


* Superglobais — Superglobais são variáveis nativas que estão sempre disponíveis em todos escopos
* $GLOBALS — Referencia todas variáveis disponíveis no escopo global
* $_SERVER — Informação do servidor e ambiente de execução
* $_GET — HTTP GET variáveis
* $_POST — HTTP POST variables
* $_FILES — HTTP File Upload variáveis
* $_REQUEST — Variáveis de requisição HTTP
* $_SESSION — Variáveis de sessão
* $_ENV — Environment variables
* $_COOKIE — HTTP Cookies
* $php_errormsg — A mensagem de erro anterior
* $HTTP_RAW_POST_DATA — Informação não-tratada do POST
* $http_response_header — Cabeçalhos de resposta HTTP
* $argc — O número de argumentos passados para o script
* $argv — Array de argumentos passados para o script

> **ATENÇÂO:** No PHP 4.2.0 e versões posteriores, o valor padrão da diretiva register_globals é off. Esta é a maior modificação no PHP. Ter register_globals off afeta o conjunto de variáveis pré-definidas disponíveis no escopo global. Por exemplo, para obter a variável DOCUMENT_ROOT você usará $_SERVER['DOCUMENT_ROOT'] em vez de $DOCUMENT_ROOT, ou $_GET['id'] da URL http://www.example.com/test.php?id=3 em vez de $id, ou $_ENV['HOME'] em vez de $HOME.

> **ATENÇÂO:** Mesmo que ambas variáveis, superglobais e HTTP_*_VARS existam ao mesmo tempo; não serão idênticas, então modificar uma não alterará a outra.

### Escopo de variáveis

O escopo de uma variável é o contexto onde foi definida. A maioria das variáveis do PHP tem somente escopo local. Este escopo local inclui os arquivos incluídos e requeridos

EXEMPLO: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Variaveis/variaveis_escopo.php)

#### Global
Uma maneira de acessar variáveis do escopo global é utilizando o array especial $GLOBALS definido pelo PHP.
Outra maneira usando a palavra chave **global**.

EXEMPLO: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Variaveis/variaveis_escopo.php)

#### STATIC

Outro recurso importante do escopo de variáveis é a variável static. Uma variável estática existe somente no escopo local da função, mas não perde seu valor quando o nível de execução do programa deixa o escopo. 

Exemplo:

```php
function Teste()
{
    $a = 0;
    echo $a;
    $a++;
}
```

Essa função é inútil, já que cada vez que é chamada, define $a com o valor 0, e imprime 0. A instrução $a++ , que aumenta o valor da variável, não tem sentido já que assim que a função termina a variável $a desaparece. 

```php
function Teste()
{
    static $a = 0;
    echo $a;
    $a++;
}
```

Agora, a variável $a é inicializada apenas na primeira chamada da função e cada vez que a função test() for chamada, imprimirá o valor de $a e depois o incrementará.

Variáveis estáticas fornecem uma solução para lidar com funções recursivas. Uma função recursiva é aquela chama a si mesma. Cuidados devem ser tomados quando escrever funções recursivas porque é possível que ela continue na recursão indefinidamente. Deve-se assegurar que há uma maneira adequada de terminar a recursão. A seguinte função recursiva conta até 10, utilizando a variável estática $count para saber quando parar:

```php
function Teste()
{
    static $count = 0;

    $count++;
    echo $count;
    if ($count < 10) {
        Teste();
    }
    $count--;
}
```

### Variáveis variáveis

As vezes, é conveniente possuir variáveis com nomes variáveis. Isto é, o nome de uma variável que pode ser definido e utilizado dinamicamente. 

Exemplo:

```php
$a = 'hello';
$$a = 'world';
echo "$a ${$a}" . PHP_EOL; // Saida :"hello world"
```

Para poder utilizar variáveis variáveis com arrays, você precisa resolver um problema de ambiguidade. Isso é, se você escrever $$a[1] o interpretador precisa saber que se deseja utilizar $a[1] como uma variável ou que se deseja usar $$a como uma variável e [1] como o índice dessa variável. A sintaxe para resolver essa ambiguidade é **${$a[1]}** para o primeiro caso e **${$a}[1]**, para o segundo.

Propriedades de classes também podem ser acessadas utilizando-se nomes de propriedades variáveis.

Exemplo:

```php
echo $foo->$bar . "\n";
echo $foo->{$baz[1]} . "\n";
```

### Variáveis de fontes externas

#### Formulários HTML (GET e POST) 

Quando um formulário é submetido para um script PHP, a informação deste formulário estará automaticamente disponível ao script. Há algumas maneiras de acessar estas informações, por exemplo:

```php
echo $_POST['username'];
echo $_REQUEST['username'];
```

A solicitação de uma URL com variáveis pode ser acessada pelo $_GET

## Estruturas de Controle

###Condições
* **IF**  
Permite a execução condicional de fragmentos de código. Se uma expressão for avaliada como TRUE, o PHP executará a declaração, e se avaliá-la como FALSE - ignorá-la.
Exemplo:

```php
if ($a > $b)
  echo "a is bigger than b";
```

* **ELSE**  
O else estende a instrução if para executar outras caso a expressão no if retornar FALSE. 
Exemplo:

```php
if ($a > $b) {
  echo "a is greater than b";
} else {
  echo "a is NOT greater than b";
}
```

* **ELSEIF (ELSE IF)**  
Como o else, estende um if para executar instruções diferentes no caso da expressão if original ser avaliada como FALSE. Entretanto, diferentemente do else, executará uma expressão alternativa somente se a expressão condicional do elseif for avaliada como TRUE. 
Exemplo:

```php
if ($a > $b) {
    echo "a is bigger than b";
} elseif ($a == $b) {
    echo "a is equal to b";
} else {
    echo "a is smaller than b";
}
```

* **IFELSE Ternário (versão reduzida)**  
É possível utilizar o operador ternário para criar um IFELSE
Exemplo:

```php
// Atribuição de um valor padrão a uma variável
// Versão "padrão"
if (!isset($variavel)) {
$variavel = 'valor padrão';
} else {
$variavel = $variavel;
}
// Versão usando operador ternário
$variavel = (!isset($variavel)) ? 'valor padrão' : $variavel;
```

Exercício: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Estruturas-de-Controle/ifelse.php)

* **SWITCH**  
A declaração switch é similar a uma série de declarações IF na mesma expressão. Em muitos casos, se deseja comparar as mesmas variáveis (ou expressões), com diferentes valores, e executar pedaços diferentes de código dependendo de qual valor ela é igual. Esta é exatamente a serventia da declaração switch.
Exemplo:

```````php
if ($i == 0) {
    echo "i equals 0";
} elseif ($i == 1) {
    echo "i equals 1";
} elseif ($i == 2) {
    echo "i equals 2";
}

switch ($i) {
    case 0:
        echo "i equals 0";
        break;
    case 1:
        echo "i equals 1";
        break;
    case 2:
        echo "i equals 2";
        break;
}
```````

> Nota: Note que o switch/case faz comparação frouxa, ou seja é como se utiliza-se do operador == .
A estrutura do switch permite o uso de strings.

```````php
switch ($i) {
    case "apple":
        echo "i is apple";
        break;
    case "bar":
        echo "i is bar";
        break;
    case "cake":
        echo "i is cake";
        break;
}
```````

 A declação switch executa linha por linha (na verdade, declaração por declaração). No início nenhum código é executado. Somente quando uma declaração case é encontrada com um valores correspondente ao valor da expressão do switch, o PHP começará a executar a declaração. O PHP continuará a executar a declaração até o fim do bloco switch, ou até a primeira declaração break encontrada. Se não for escrita uma declaração break ao final da lista de declarações do case, o PHP continuará executando as declarações dos próximos cases. Por exemplo:
```````php
switch ($i) {
    case 0:
        echo "i equals 0";
    case 1:
        echo "i equals 1";
    case 2:
        echo "i equals 2";
}
```````

A lista de declarações de um case também podem estar vazia, passando o controle da lista de declarações para o próximo case.
```````php
switch ($i) {
case 0:
case 1:
case 2:
    echo "i is less than 3 but not negative";
    break;
case 3:
    echo "i is 3";
}
```````

Um case especial é o default. Este case corresponde a tudo que não foi correspondido pelos outros cases. Por exemplo:
```````php
switch ($i) {
    case 0:
        echo "i equals 0";
        break;
    case 1:
        echo "i equals 1";
        break;
    case 2:
        echo "i equals 2";
        break;
    default:
       echo "i is not equal to 0, 1 or 2";
}
```````

Exemplo: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Estruturas-de-Controle/switch.php)

###Loops

* **WHILE**  
Laços while são os mais simples tipos de laços do PHP.
A declaração while dirá ao PHP para executar as declarações aninhadas repetidamente, enquanto a expressão do while forem avaliadas como TRUE. O valor da expressão é checado a cada vez que o laço é iniciado. 
Exemplos:

```php

$i = 1;
while ($i <= 10) {
    echo $i++;  /* the printed value would be
                   $i before the increment
                   (post-increment) */
}
```
```php
$i = 1;
while ($i <= 10):
    echo $i;
    $i++;
endwhile;
```

* **DO-WHILE**  
Os laços do-while é muito similar aos laços while, com exceção que a expressão de avaliação é verificada ao final de cada iteração em vez de no começo.
A primeira iteração do laço do-while sempre é executada.
Só há uma sintaxe para o laço do-while:
```php
$i = 0;
do {
    echo $i;
} while ($i > 0);
```

* **FOR**  
Os laços for são os mais complexo no PHP. Possui comportamento semelhante ao C. A sintaxe do laço for é:
```php
for (expr1; expr2; expr3)
    statement
```
No começo de cada iteração a expr2 é avaliada. Se a avaliada como TRUE, o laço continuará e as instruções aninhada serão executadas. Se avaliada como FALSE, a execução do laço terminará.
No final de cada iteração, a expr3 é avaliada (executada).

Exemplos:
```````php
/* exemplo 1 */

for ($i = 1; $i <= 10; $i++) {
    echo $i;
}

/* exemplo 2 2 */

for ($i = 1; ; $i++) {
    if ($i > 10) {
        break;
    }
    echo $i;
}

/* exemplo 3 */

$i = 1;
for (; ; ) {
    if ($i > 10) {
        break;
    }
    echo $i;
    $i++;
}

/* exemplo 4 */

for ($i = 1, $j = 0; $i <= 10; $j += $i, print $i, $i++);

/*exemplo 5*/
for($col = 'R'; $col != 'AD'; $col++) {
    echo $col.' ';
}
```````

> **Nota** for não funciona para array e objetos. Para isso, use foreach.

Exercício: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Estruturas-de-Controle/for.php)

* **FOREACH**  
O construtor foreach fornece uma maneira fácil de iterar sobre arrays. O foreach funciona somente em arrays e objetos, e emitirá um erro ao tentar usá-lo em uma variável com um tipo de dado diferente ou em uma variável não inicializada.

```php
foreach (array_expression as $value)
    statement

foreach (array_expression as $key => $value)
    statement
```
> **Nota**: No PHP 5, quando o foreach inicia sua primeira execução, o ponteiro interno do array é automaticamente redefinido para o primeiro elemento. Isso indica que não é necessário chamar a função reset() antes de um laço foreach.
Como o foreach depende do ponteiro interno do array no PHP 5, modificá-lo dentro de um laço pode levar a comportamentos inesperados.

O código a seguir não é recomendável:
```````php
foreach (array(1, 2, 3, 4) as &$value) {
    $value = $value * 2;
}
```````
> **Aviso** A referência a um $value e o último elemento do array irão permanecer mesmo após o laço foreach finalizar. É recomendável destruí-la com a função unset().  


> **Nota**: O foreach não possui suporte a habilidade de suprimir mensagens de erro utilizando o '@'.

Exemplos:
```````php
$arr = array("one", "two", "three");
reset($arr);
while (list($key, $value) = each($arr)) {
    echo "Key: $key; Value: $value<br />\n";
}

foreach ($arr as $key => $value) {
    echo "Key: $key; Value: $value<br />\n";
}
```````

* **CONTINUE**  
continue é utilizado em estruturas de laço para pular o resto da iteração atual, e continuar a execução na validação da condição e, então, iniciar a próxima iteração.

> Nota : No PHP a instrução switch é considerado uma estrutura de laço para os propósitos do continue. O continue se comporta como o break (quando nenhum argumento é passado). Se um switch está dentro de um laço, continue 2 irá continuar a próxima interação do laço externo.

O continue aceita um argumento numérico opcional que diz quantos níveis de laços aninhados deve pular. O valor padrão é 1, saltando para o final do laço atual.

```````php
while (list($key, $value) = each($arr)) {
    if (!($key % 2)) { // pula membros pares
        continue;
    }
    do_something_odd($value);
}
```````

Abaixo está um exemplo do que não se deve fazer.
```````php
for ($i = 0; $i < 5; ++$i) {
    if ($i == 2)
        continue
    print "$i\n";
}
```````
A partir do PHP 5.4.0, o exemplo acima irá causar um erro do tipo E_COMPILE_ERROR.

> Nota: continue 0; não é válido. Não é possível passar variáveis como argumento (ex., $num = 2; continue $num;).

* **BREAK**  
break finaliza a execução da estrutura for, foreach, while, do-while ou switch atual.
break aceita um argumento numérico opcional que diz quantas estruturas aninhadas deverá interromper. O valor padrão é 1, somente a estrutura imediata é interrompida.  

```````php
$arr = array('one', 'two', 'three', 'four', 'stop', 'five');
while (list(, $val) = each($arr)) {
    if ($val == 'stop') {
        break;    /* You could also write 'break 1;' here. */
    }
    echo "$val<br />\n";
}

/* Using the optional argument. */

$i = 0;
while (++$i) {
    switch ($i) {
    case 5:
        echo "At 5<br />\n";
        break 1;  /* Exit only the switch. */
    case 10:
        echo "At 10; quitting<br />\n";
        break 2;  /* Exit the switch and the while. */
    default:
        break;
    }
}
```````

> Nota: as mesmas regras do continue valem para o break.


Exercícios: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Estruturas-de-Controle/break.php)

## Construtor de Linguagem

### Construtores de saída

* die() e exit()  
Construtores de linguagem equivalentes, encerram a execução do script. Não há nenhum diferença entre os dois.
Pode-se passar um parâmetro para ser impresso antes de se encerrar a execução.

Exemplos:

````php
//exit program normally
exit;
exit();
exit(0);

//exit with an error code
exit(1);
exit(0376); //octal
````

* echo()  
Utilizado para exibir uma ou mais strings.

echo não é uma função e não se comporta como uma função, então não é obrigatório usar parênteses. echo não retorna nenhum valor, sendo recomendado o uso para aplicações web.

echo também tem um sintaxe curta, onde você pode imediatamente abrir a tag com o sinal de igual. Esta sintaxe curta funciona habilitando a definição da configuração short_open_tag.

`I have <?=$foo?> foo.`

Exemplos: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/Construtor-de-Linguagem/echo.php)

* return  
A declaração return retorna o controle do programa para o módulo que o chamou. A execução continuará na expressão seguinte à invocação do módulo.

Se chamada dentro de uma função, a declaração return terminará imediatamente sua execução, e retornará seus argumentos como valor à chamada da função. A declaração return também terminar a execução de uma declaração eval() ou um arquivo de script.

Se chamada no escopo global, a execução do script corrente é finalizada. Se o arquivo de script corrente for incluído ou requerido com as funções include ou or require, o controle é passado de volta ao script que está chamando. Além disso, se o script corrente foi incluído com a função include, o valor informado ao return será retornado como o valor da chamada de include. 

> **Nota**: Se nenhum parâmentro for informado, e os parênteses omitidos, NULL será retornado. Chamar return com parênteses, mas sem argumentos resultará em um erro de interpretação.  
 Se utilizar return ($a); não se estará retornando uma variável, mas sim o resultado da expressão ($a) .  

* print  
Construtor utilizado para imprimir uma string na tela.

Diferente do echo, só aceita um único parâmetro:

````php
//funciona
echo 1,23,4,5,'ola';

//não funciona
print 1,23,4,5,'ola';
````

print, diferente do echo, sempre retorna um valor, sendo possível utilizá-lo em expressões:

````php
//funciona
$x = (5 + print 5); // 5 
var_dump( $x ); // 6

//não funciona
$x = (5 + echo 5); // 5 
var_dump( $x ); // 6
````

### Construtores de avaliação

* empty()  
Determina se uma variável é considerada vazia. Uma variável é considerada vazia se não existir ou seu valor é igual FALSE. A função empty() não gera um aviso se a variável não existir.

O que é visto abaixo é considerado vazio:

"" (uma string vazia)  
0 (0 como um inteiro)  
0.0 (0 como um ponto flutuante)  
"0" (0 como uma string)  
NULL  
FALSE  
array() (um array vazio)  
$var; (uma variável declarada, mas sem valor)

Exemplo:

```````php
$var = 0;

// Evaluates to true because $var is empty
if (empty($var)) {
    echo '$var is either 0, empty, or not set at all';
}

// Evaluates as true because $var is set
if (isset($var)) {
    echo '$var is set even though it is empty';
}
```````

* eval()  
A função eval() executa a string dada no parâmetro como código PHP. eval() executa o código como se inclui-se um novo arquivo PHP.

`````php
$string = 'taça';
$name = 'café';
$str = 'Esta é uma $string com o meu $name nela.';
echo $str. "\n";
eval("\$str = \"$str\";");
echo $str . "\n";
`````

* include e include_once  
A declaração include inclui e avalia o arquivo informado.

Os arquivos são incluídos baseando-se no caminho do arquivo informado ou, se não informado, o include_path especificado. Se o arquivo não for encontrado no include_path, a declaração include checará no diretório do script que o executa e no diretório de trabalho corrente, antes de falhar. O construtor include emitirá um aviso se não localizar o arquivo.

Quando um arquivo é incluído, o código herda o escopo de variáveis da da linha que a inclusão ocorrer. Qualquer variável disponível no arquivo que incluiu estará disponível no arquivo incluído, daquela linha em diante. Entretanto, todas as funções e classes definidas no arquivo incluído estarão no escopo global.

Exemplos:
````php
vars.php
<?php

$color = 'green';
$fruit = 'apple';

?>

test.php
<?php

echo "A $color $fruit"; // A

include 'vars.php';

echo "A $color $fruit"; // A green apple

?>
````

Manipulando Retornos: o include retorna FALSE ao falhar e emite um aviso. Inclusões bem sucedidas, ao menos que seja sobrescritas pelo arquivo incluído, retornam 1. É possível utilizar a declaração return dentro do arquivo incluído para finalizar o processamento e retornar para o arquivo que o incluiu. Além disso, é possível retornar valor a partir do arquivo incluído. Pode-se usar o valor do arquivo incluído como em uma função normal. 

Pelo fato do include ser um construtor especial da linguagem, parênteses não são necessários ao redor do argumento. Tome cuidado ao comparar valores de retorno.

````php
// won't work, evaluated as include(('vars.php') == TRUE), i.e. include('')
if (include('vars.php') == TRUE) {
    echo 'OK';
}

// works
if ((include 'vars.php') == TRUE) {
    echo 'OK';
}
````

A declaração include_once inclui e avalia o arquivo informado durante a execução do script. Este é um comportamento similar a declaração include, com a única diferença que, se o código do arquivo já foi incluído, não o fará novamente, e o include_once retornará TRUE. Como o nome sugere, o arquivo será incluído somente uma vez.

* require e require_once

A declaração require é idêntica a include exceto que em caso de falha também produzirá um erro fatal de nível E_COMPILE_ERROR. 

````php
// o código abaixo imprime o FATAL_ERROR na tela caso o arquivo vars.php não seja localizado
if (require('vars.php') == TRUE) {
    echo 'OK';
}

// o código abaixo suprime o erro, no entanto encerra a execução do script devido ao FATAL_ERROR
if ((@require 'vars.php') == TRUE) {
    echo 'OK';
}
````

### Outros Construtores

* isset()
isset verifica se a variável é definida. isset() retornará FALSE se for usada em uma variável com o valor NULL. Lembrando que no PHP um byte NULL ("\0") é diferente da constante NULL.

Se múltiplos parâmetros são fornecidos, então isset() retornará TRUE somente se todos os parâmetros são definidos. A avaliação vai da esquerda para direita e pára logo que encontra uma variável não definida.

Exemplo:

````php
$var = '';

// Será interpretado como TRUE imprimindo o texto.
if (isset($var)) {
    echo "Essa variável existe.";
}

// No próximo exemplo será usado var_dump para mostrar
// o valor de retorno de isset().

$a = "teste";
$b = "outrotest";

var_dump( isset($a) );      // TRUE
var_dump( isset ($a, $b) ); // TRUE

unset ($a);

var_dump( isset ($a) );     // FALSE
var_dump( isset ($a, $b) ); // FALSE

$foo = NULL;
var_dump( isset ($foo) );   // FALSE
````

Também serve para chaves associativas de matrizes:

````php
$a = array ('test' => 1, 'hello' => NULL);

var_dump( isset ($a['test']) );            // TRUE
var_dump( isset ($a['foo']) );             // FALSE
var_dump( isset ($a['hello']) );           // FALSE

// A chave 'hello' é igual a NULL sendo considerada como inexistente
// Se quiser verificar o valor NULL da chave tente:
var_dump( array_key_exists('hello', $a) ); // TRUE
````

> **Aviso** isset() somente funciona com variáveis, passando qualquer outra coisa resultará em um erro do analisador. Para verificar se constantes estão definidas, use a função defined().

* **unset()**  
unset() destrói a variável especificada. unset() aceita apenas variáveis, mas não é necessário verificá-las antes.

Exemplos:

````php
// destroy a single variable
unset($foo);

// destroy a single element of an array
unset($bar['quux']);

// destroy more than one variable
unset($foo1, $foo2, $foo3);
````

O comportamento de unset() pode variar dentro de uma função dependendo do tipo de variável que você está tentando destruir.

Se utilizar unset() em uma variável global dentro de uma função, somente a variável local será destruída. A variável no ambiente que foi chamada terá o mesmo valor como antes da execução de unset().

Exemplo: 

````php
function destroy_foo()
{
    global $foo;
    unset($foo);
}

$foo = 'bar';
destroy_foo();
echo $foo;
````

Se você quer usar unset() na variável global dentro de uma função, você pode usar o array $GLOBALS

````php
function foo() 
{
    unset($GLOBALS['bar']);
}

$bar = "something";
foo();
````

Se a variável for passada por referencia e a função unset() estiver dentro de uma função, apenas a variável local será destruída. A variável no ambiente que chamou a função onde esta unset() irá manter o mesmo valor de antes da utilização de unset().

````php
function foo(&$bar)
{
    unset($bar);
    $bar = "blah";
}

$bar = 'something';
echo "$bar\n";

foo($bar);
echo "$bar\n";
````

Se for utilizado unset() com uma variável estática dentro de uma função, unset() destrói a variável somente no contexto do resto da função. Chamada seguintes irão restaurar o valor anterior da variável. todas as suas referências.

````php
function foo()
{
    static $bar;
    $bar++;
    echo "Before unset: $bar, ";
    unset($bar);
    $bar = 23;
    echo "after unset: $bar\n";
}

foo();
foo();
foo();
````

> **Notas:** É possível usar unset em propriedades de objetos visíveis no contexto atual.
Não é possível usar unset em $this dentro de um método de objeto desde o PHP 5.

* **list()**  
list() cira uma lista de variáveis similar a um array.

Exemplos:
````php
$info = array('Café', 'marrom', 'cafeína');

// Listando todas as variáveis
list($bebida, $cor, $substancia) = $info;
echo "$bebida é $cor e $substancia o faz especial.\n";

// Listando apenas alguns deles
list($bebida, , $substancia) = $info;
echo "$bebida tem $substancia.\n";

// Ou ignoramos os primeiros valores para conseguir apenas o último 
list( , , $substancia) = $info;
echo "I need $substancia!\n";

// list() não funciona com strings
list($bar) = "abcde";
var_dump($bar); // NULL
````

É possível usar list para com índices de arrays, mas ele não mantém a ordem dos elementos.

Exemplo:
````php
$info = array('café', 'marrom', 'cafeína');

list($a[0], $a[1], $a[2]) = $info;

var_dump($a);
````

> **Atenção** A função list() assinala os valores começando pelos parâmetros da direita. Se você está usando variáveis normais, então não precisa se preocupar com esse detalhe. Mas se você está usando arrays com índices você normalmente iria esperar que a ordem dos índices no array fosse da esquerda para a direita, mas não é isso que acontece. O índice é criado na ordem reversa.  

> **Nota** list() funciona somente com arrays numéricos e espera que esses índices comecem de 0 (zero).

## Constantes  
Uma constante é um identificador para um valor único. Como o nome sugere, esse valor não pode mudar durante a execução do script (exceto as constantes mágicas, que não são constantes de verdade). As constantes são case-sensitive por padrão. Por convenção, identificadores de constantes são sempre em maiúsculas.

Exemplos:

````php
// Nomes de constantes válidos
define("FOO",     "alguma coisa");
define("FOO2",    "alguma outra coisa");
define("FOO_BAR", "alguma coisa mais");

// Nomes de constantes inválidas
define("2FOO",    "alguma coisa");

// Isto é válido, mas deve ser evitado:
// O PHP pode vir a fornercer uma constante mágica
// que danificará seu script
define("__FOO__", "alguma coisa");
````

Como as superglobals, o escopo de uma constante é global. Você pode acessar constantes de qualquer lugar em seu script sem se preocupar com o escopo.

No PHP é possível definir as constantes de duas maneiras distintas:  
````php
const FOO = 'BAR';
define('FOO', 'BAR');
````

A diferença fundamental entre essas duas formas é que const define constantes em tempo de compilação, enquanto que define() os define em tempo de execução. Isso faz com que a const tenha algumas desvantagens.  
````php
if (...) {
    const FOO = 'BAR';    // invalid
}
// but
if (...) {
    define('FOO', 'BAR'); // valid
}
````

Usando define(), é possível gerá-las e validá-las em execução. Exemplo:  
````php
if (!defined('FOO')) {
    define('FOO', 'BAR');
}
````

const aceita apenas valores como numeros, string ou outra constante como true, false, null, \__FILE__ ; enquanto que define() aceitam valores e expressões. Arrays não são suportados por nenhuma das duas. Exemplos:  
````php
const BIT_5 = 1 << 5;    // valid since PHP 5.6, invalid previously
define('BIT_5', 1 << 5); // always valid
````

###Constantes Mágicas  
O PHP fornece um grande número de constantes predefinidas para qualquer script que execute. A maioria dessas constantes, entretanto, são criadas por várias extensões, e estarão presentes somente quando essas extensões estiverem disponíveis, tanto por carregamento dinâmico quanto por compilação direta.

|Nome             |Descrição                                                                                            |
|-----------------|-----------------------------------------------------------------------------------------------------|
| \__LINE__	  | O número da linha corrente do arquivo.                                                              |
| \__FILE__	  | O caminho completo e nome do arquivo com links simbólicos resolvidos. Se utilizado dentro de um include, o nome do arquivo incluído será retornado. |
| \__DIR__	  | O diretório do arquivo. Se usado dentro de um include, o diretório do arquivo incluído é retornado. É equivalente a dirname(\__FILE__). O nome do diretório não possui barra no final, a não ser que seja o diretório raiz. |
| \__FUNCTION__   | O nome da função.                                                                                 |
| \__CLASS__	  | O nome da classe. O nome da classe inclui o namespace em que foi declarado (por exemplo, Foo\Bar). Note que a partir do PHP 5.4, \__CLASS__ também funcionará em traits. Quando utilizada em um método trait, \__CLASS__ é o nome da classe que está utilizando a trait. |
| \__TRAIT__	| O nome do trait. O nome do trait inclui o namespace em que foi declarado (por exemplo, Foo\Bar). |
| \__METHOD__	| O nome do método da classe. |
| \__NAMESPACE__	| O nome do namespace corrente. |

###Namespace  
Namespaces são uma forma de encapsular itens.

No mundo do PHP, namespaces são projetados para resolver dois problemas que os autores de bibliotecas e aplicações encontrar ao criar elementos de código reutilizáveis, como classes ou funções:  
1. Conflito de nomes entre código que você criar, e PHP classes / funções / constantes internas ou de terceiros classes / funções / constantes.  
2. Capacidade de criar alias (ou encurtar) Nomes_Extra_Longos, de atenuar o primeiro problema, melhorando a legibilidade do código-fonte.  

Exemplo:  
````php
namespace my\name;

class MyClass {}
function myfunction() {}
const MYCONST = 1;

$a = new MyClass;
$c = new \my\name\MyClass;

$a = strlen('hi');

$d = namespace\MYCONST; 
      
$d = __NAMESPACE__ . '\MYCONST';
echo constant($d);
````  

* **Definindo Namespaces**  
Embora qualquer código PHP válido pode ser contido dentro de um namespace, apenas os seguintes tipos de código são afetados por namespaces: classes (incluindo underlines e traços), interfaces, funções e constantes.  

Namespaces são declaradas usando a palavra-chave namespace. Um arquivo que contém um namespace deve declarar o namespace na parte superior do arquivo antes de qualquer outro código. 
Exemplo:  
````php
namespace MyProject;
namespace MyProject\Sub\Level; //sub namespace

const CONNECT_OK = 1;
class Connection { /* ... */ }
function connect() { /* ... */ }
````  

````php
<html>
<?php
namespace MyProject; // fatal error - namespace must be the first statement in the script
```` 

Para declarar mais de um namespace em um arquivo, é recomendado:  
````php
<?php
namespace MyProject {

const CONNECT_OK = 1;
class Connection { /* ... */ }
function connect() { /* ... */  }
}

namespace AnotherProject {

const CONNECT_OK = 1;
class Connection { /* ... */ }
function connect() { /* ... */  }
}
````  

* **Importando\Criando Alias**

A capacidade de se referir a um nome totalmente qualificado externo com um alias, ou importação, é uma característica importante de namespaces. Isto é semelhante à capacidade dos sistemas de arquivos baseados em UNIX para criar links simbólicos para um arquivo ou para um diretório.  

Para criar um alias, utiliza-se use. Exemplo:  
````php
namespace foo;
use My\Full\Classname as Another;

// this is the same as use My\Full\NSname as NSname
use My\Full\NSname;

// importing a global class
use ArrayObject;

$obj = new namespace\Another; // instantiates object of class foo\Another
$obj = new Another; // instantiates object of class My\Full\Classname
NSname\subns\func(); // calls function My\Full\NSname\subns\func
$a = new ArrayObject(array(1)); // instantiates object of class ArrayObject
// without the "use ArrayObject" we would instantiate an object of class foo\ArrayObject
func(); // calls function My\Full\functionName
echo CONSTANT; // echoes the value of My\Full\CONSTANT
````  

A importação é realizada em tempo de compilação, e assim não afeta classe dinâmica, função ou nomes de constantes.  
````php  
use My\Full\Classname as Another, My\Full\NSname;

$obj = new Another; // instantiates object of class My\Full\Classname
$a = 'Another';
$obj = new $a;      // instantiates object of class Another
````  

````php
$obj = new Another; // instantiates object of class My\Full\Classname
$obj = new \Another; // instantiates object of class Another
$obj = new Another\thing; // instantiates object of class My\Full\Classname\thing
$obj = new \Another\thing; // instantiates object of class Another\thing
````  

* **Espaço Global**  
Sem definição de namespace, todas as definições de classe e função são colocados no espaço global.  
Exemplo:  
````php 
namespace A\B\C;

/* This function is A\B\C\fopen */
function fopen() { 
     /* ... */
     $f = \fopen(...); // call global fopen
     return $f;
} 
````  

Dentro de um namespace, quando o PHP encontra um nome não qualificado em um nome de classe, função ou contexto constante, ele os resolve com prioridades diferentes. Os nomes de classe são sempre resolvidos para o nome do namespace atual.  
Exemplo:  
````php
namespace A\B\C;
class Exception extends \Exception {}

$a = new Exception('hi'); // $a is an object of class A\B\C\Exception
$b = new \Exception('hi'); // $b is an object of class Exception

$c = new ArrayObject; // fatal error, class A\B\C\ArrayObject not found
````  

Para as funções e constantes, o PHP irá buscar funções e constantes globais, se o namespace não existir.  
Exemplo: 
````php
namespace A\B\C;

const E_ERROR = 45;
function strlen($str)
{
    return \strlen($str) - 1;
}

echo E_ERROR, "\n"; // prints "45"
echo INI_ALL, "\n"; // prints "7" - falls back to global INI_ALL

echo strlen('hi'), "\n"; // prints "1"
if (is_array('hi')) { // prints "is not array"
    echo "is array\n";
} else {
    echo "is not array\n";
}
````

Exercícios: [LINK](https://github.com/lisura/php_certification/blob/master/Questoes/PHP_BASICO/constantes/constantes_magicas.php)

## Extensões  

Existem diversas extensões disponíveis para tarefas de programação especificas.  
AS extensões são adicionadas e habilitadas no arquivo de configuração do Php, php.ini .  
Exemplo:  
````
extension=php_curl.dll
````  

### PECL (PHP EXTENSION COMMUNITY LIBRARY)  
PEAR (PHP Extension and Application Repository) é um repositório de distribuição de pacotes de código PHP independentes de terceiros que busca manter um padrão estrutural das bibliotecas e classes.  
O PECL, similar ao PEAR, é um repositório de pacotes de extensões C compiladas para o PHP. Por serem programas em C, são mais eficientes que os pacotes PEAR. Entre as extensões do PECL, existem módulos para XML, banco de dados, envio de email, etc.  
Tanto os pacotes PEAR quando as extensões PECL são instaladas, desinstaladas e atualizadas utilizando PEAR package manager.  

### CORE EXTENSIONS 
O PHP possuí elementos de linguagem fazem parte de seu núcleo. Não são extensões propriamente ditas, já que não é possível removê-las.
Entre elas: Arrays, Classes, Objetos, Data/Hora, Urls, etc.  

### Regras de nomenclatura em espaço de usuário  
Espaço de usuário refere-se as aplicações que são executadas fora do kernel do PHP.  

No escopo global de construtores de Namespace temos:  
* funções
* classes
* interfaces
* constantes (menos constantes de classes)
* variáveis definidas fora de funções e métodos  

A lista a seguir dá uma visão geral de quais direitos o projeto do PHP reserva para si, quando escolhe nomes para novos identificadores internos.  

* PHP detém o escopo de alto nível, mas tenta achar nomes descritivos decentes e evita qualquer conflito óbvio.
* Nomes de funções usam sublinhado (_) entre palavas, enquanto nomes de classe usam a notação camelCase e PascalCase.
* O PHP prefixará quaisquer símbolos globais de uma extensão com o nome da extensão. Exemplos:
````php
curl_close()
mysql_query()
PREG_SPLIT_DELIM_CAPTURE
new DOMDocument()
strpos() //exemplo de um erro do passado
new SplFileObject()
````
* Iterators e Exceptions são, no entanto, simplesmente sufixados com "Iterator" e "Exception." Exemplos:  
ArrayIterator,
LogicException.
* O PHP reserva todos os símbolos começando com __ como mágicos. É recomendado que você não crie símbolos começando com __ a não ser que você queira usar a funcionalidade mágica documentada. Exemplos:
````php
__get
__autoload()
````

## Configurações  

Os arquivos de configuração do PHP estabelecem as configurações iniciais para as aplicações, servidores e sistemas operacionais.  

### php.ini  
O php.ini é lido quando o PHP é iniciado. Para as versões de módulo de servidor, isso acontece apenas quando o servidor web for iniciado. Para as versões CGI e CLI, isso acontece a cada invocação.  

O php.ini é carregado pelo PHP em diversos locais, nesta ordem:
* Local específico do módulo SAPI
* A variável de ambiente PHPRC.
* A Localização do arquivo php.ini pode ser definida para versões diferentes do PHP. As seguintes chaves do registro são examinadas na ordem: [HKEY_LOCAL_MACHINE\SOFTWARE\PHP\x.y.z], [HKEY_LOCAL_MACHINE\SOFTWARE\PHP\x.y] e [HKEY_LOCAL_MACHINE\SOFTWARE\PHP\x], onde x, y e z significam a versão maior, menor e release do PHP. Se houver um valor para IniFilePath nestas chaves, então o primeiro encontrado será utilizado para a localização do php.ini (apenas Windows).
[HKEY_LOCAL_MACHINE\SOFTWARE\PHP], valor de IniFilePath (Somente Windows).
* Diretório de trabalho atual (exceto CLI)
* O diretório do servidor web (para módulo SAPI), ou diretório do PHP (caso contrário, no Windows).
* Diretório do Windows (C:\windows ou C:\winnt) (para Windows), ou a opção de tempo de compilação --with-config-file-path .

O uso de variáveis de ambiente podem ser usadas no php.ini . Exemplo:  
````php
; PHP_MEMORY_LIMIT is taken from environment
memory_limit = ${PHP_MEMORY_LIMIT}
````

### user.ini  
o PHP tem suporte para arquivos de configuração INI por cada diretório. Esses arquivos são processados apenas pelo CGI/FastCGI SAPI. Se está usando Apache, use arquivos .htaccess para o mesmo efeito.  

Somente configurações INI com os modos PHP_INI_PERDIR e PHP_INI_USER serão reconhecidos nos arquivos INI estilo .user.ini.  

### Onde uma configuração pode ser definida?

Existem modos que determinam quando e onde uma diretiva do PHP pode ou não pode ser definida. Por exemplo, algumas definições podem ser feitas em um script PHP usando ini_set(), enquanto outras só podem ser feitas no php.ini ou httpd.conf.  

Quando usar o PHP como módulo do Apache, pode mudar as configurações usando diretivas nos arquivos de configuração do Apache (ex.: httpd.conf e .htaccess). É necessário os privilégios "AllowOverride Options" ou "AllowOverride All" para fazer isso.

Definição dos modos PHP_INI_*  

| Modo	          | Significado                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------------|
|PHP_INI_USER     | A entrada pode ser definida nos scripts do usuário (com ini_set()) ou no registro do Windows. Desde o PHP 5.3 a entrada pode ser definida no .user.ini |
| PHP_INI_PERDIR  | A entrada pode ser definida no php.ini, .htaccess, httpd.conf ou .user.ini                          |
| PHP_INI_SYSTEM  | A entrada pode ser definida no php.ini ou httpd.conf                                                |
| PHP_INI_ALL     | A entrada pode ser definida em qualquer lugar                                                       |

[Lista de diretivas do php.ini](https://secure.php.net/manual/pt_BR/ini.list.php)  

## Performance  

Existem duas áreas principais que afetam a performance: uso de memória e delay de tempo de execução.  

### Garbage Collection  
Todas as variáveis do PHP são armazenadas em um recipiente chamado zval. O zval possui um contador interno que marca o uso das referências as variáveis armazenadas. Um garbage cycle verifica se pode diminuir o contador e, quando chega a zero, o recurso é liberado.  
Para melhorar a performance, os zval são colocados em um "root buffer", onde o algorítimo garante que eles sejam colocados apenas uma única vez. Apenas quando o buffer fica lotado, o ciclo é disparado.  

É possível forçar a execução de um ciclo, mesmo se o buffer não estiver lotado utilizando a função gc_collect_cycles() .  

O garbage collection tenta resolver o problema de memória, mas pode causar problemas de performance.  

### OPcache  
OPcache melhora o desempenho do PHP, armazenando scripts pré-compilados na memória compartilhada, eliminando assim a necessidade de PHP para carregar e analisar scripts a cada solicitação. 

O OPcache já vem com o PHP5.5, mas precisa ser habilitado para funcionar.

