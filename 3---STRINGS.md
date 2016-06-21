# STRINGS

* [Introdução](./3---STRINGS##introdu%C3%A7%C3%A3o)
* [Quoting](./3---STRINGS#Quoting HEREDOC & NOWDOC)
* [HEREDOC & NOWDOC](./3---STRINGS#operadores)
* [Matching](./3---STRINGS#vari%C3%A1veis)
* [Extracting](./3---STRINGS#estruturas-de-controle)
* [Searching](./3---STRINGS#construtor-de-linguagem-e-fun%C3%A7%C3%B5es)
* [Replacing](./3---STRINGS#constantes)
* [Formatting](./3---STRINGS#exten%C3%A7%C3%B5es)
* [PCRE](./3---STRINGS#configura%C3%A7%C3%B5es)
* [Encodings](./3---STRINGS#performance)
***

## Introdução

### O que é o STRING?

Uma string é uma série de caracteres, onde um caractere é o mesmo que um byte. Isso significa que o PHP possui suporte a um conjunto de apenas 256 caracteres, e, portanto, não possui suporte nativo a Unicode (UTF-16). 

A string no PHP é implementada como um array de bytes e um inteiro indicando seu tamanho no buffer. 

```php
//Exemplo de String como array

$a = "String array test";
var_dump($a); 
// Return string(17) "String array test"
var_dump($a[0]); 
// Return string(1) "S"
// -- With array cast --
var_dump((array) $a); 
// Return array(1) { [0]=> string(17) "String array test"}
var_dump((array) $a[0]); 
// Return string(17) "S"
```

Não existem limitações sobre a composição dos valores da string; em particular, bytes com valor 0 (“NUL bytes”) são permitidos em qualquer lugar da string.

Esta natureza do tipo string explica o motivo de não haver o tipo "byte" disponível no PHP – as strings assumem este papel. Funções que não retornam nenhuma informação textual – por exemplo, dados arbitrários lidos de um socket de rede – continuarão retornando strings.

>algumas funções, mencionadas neste manual como não “binary safe”, podem repassar as strings para bibliotecas que ignorem os dados após o byte nulo

```php
$str = "abc\x00abc";
echo strlen($str); // => 7
echo ' -- '; // separador
$str = 'abc\x00abc';
echo strlen($str); // => 10
```

**Codificação:** a string poderá ser codificada em qualquer forma que o arquivo de script estiver codificado. Se o script estiver em ISO-8859-1, então a string vai ser codificada em ISO-8859-1. 

> Não ocorre caso o Zend Multibyte estiver ativado. Neste caso, o script pode ser escrito em uma codificação arbitrária (que é declarada explicitamente ou é detectada) e então convertida em um codificação interna, a qual será a codificação utilizada nas strings literais.

> Zend Multibyte é necessário para codificações ASCII -incompatíveis , como algumas codificações asiáticos de pré-unicode/pré-utf-8 e é usado principalmente no Japão

Funções que operam em textos podem ter que fazer certas suposições sobre como as strings foram codificadas.

EX:

1 - **substr()**, **strpos()**, **strlen()** ou **strcmp()**: assumem que a string foi codificada em alguma (qualquer) codificação de byte único. Elas trabalham com o byte e não se importam com o tipo de codificação;

2 -  **htmlentities()** e maioria das funções da extensão **mbstring**: possivelmente elas assumem um padrão se nenhuma informação lhes for passada

3 - **strcasecmp()**, **strtoupper()** e **ucfirst()**: utilizam o idioma atual setado no "setlocale()", mas elas operam byte-a-byte. Então o que tem que ser garantido é que a codificação de entrada tem que ser igual ao de saída.

4 - Na maioria das funções das extensões **intl** e **PCRE**: assume que a string esteja utilizando uma codificação específica, geralmente UTF-8

> **intl** : Internationalization Functions

> **PCRE** : Expressões Regulares

5 - **utf8_decode()** assume a codificação UTF-8 e **utf8_encode()** assume a codificação ISO-8859-1

Referência: [LINK](http://php.net/manual/pt_BR/language.types.string.php#language.types.string.details)

## Quoting, HEREDOC & NOWDOC
Uma string literal pode ser especificada de quatro formas diferentes.

+ aspas simples
+ aspas duplas
+ sintaxe heredoc
+ sintaxe nowdoc (desde o PHP 5.3.0)

### aspas simples

A maneira mais simples de se especificar uma string é delimitá-la entre aspas simples (').

Para especificar um apóstrofo, escape-o com uma contrabarra (\). Para especificar uma contrabarra literal, dobre-a (\\). Todas as outras ocorrências da contrabarra serão tratadas como uma contrabarra literal: isso significa que outras sequências de escape que se esteja acostumado a utilizar, como \r ou \n, serão literalmente impressas em vez de ter qualquer significado especial

```php
// => $php /var/www/php_certification/Examples/STRINGS/string_aspas_simples.php
$string = 'Uso livre de \'  \r ou \n ou \ ou \\ ';
echo $string.PHP_EOL;
$justDo = ' shake';
$string = 'Do the Harlem $justDo';
echo $string.PHP_EOL;
$string = 'Do the Harlem \$justDo';
echo $string.PHP_EOL;
```

### aspas duplas

Se a string for delimitada entre aspas duplas ("), o PHP irá interpretar mais sequências de escape como caracteres especiais conforme a tabela:

Sequências | Significado
--- | ---
\n | fim de linha (LF ou 0x0A (10) em ASCII)
\r | retorno de carro (CR ou 0x0D (13) em ASCII)
\t | TAB horizontal (HT ou 0x09 (9) em ASCII)
\v | TAB vertical (VT ou 0x0B (11) em ASCII) (desde o PHP 5.2.5)
\e | escape (ESC or 0x1B (27) em ASCII) (desde o PHP 5.4.4)
\f | form feed (FF ou 0x0C (12) em ASCII) (desde o PHP 5.2.5)
\\ | contrabarra ou barra invertida
\$ | sinal de cifrão
\" | aspas duplas
\[0-7]{1,3} | a sequência de caracteres correspondente a expressão regular é um caractere em notação octal, que silenciosamente é extravasada para caber em um byte (e.g. "\400" === "\000")
\x[0-9A-Fa-f]{1,2} | a sequência de caracteres correspondente a expressão regular é um caractere em notação hexadecimal
\u{[0-9A-Fa-f]+} | a sequência de caracteres correspondente a expressão regular é um código Unicode, que será impresso como uma string que representa um código UTF-8 (adicionado no PHP 7.0.0)

Como com as strings entre aspas simples, escapar qualquer outro caractere resultará em uma contrabarra sendo impressa.


### sintaxe heredoc

### sintaxe nowdoc



## Matching

## Extracting

## Searching

## Replacing

## Formatting

## PCRE

## Encodings