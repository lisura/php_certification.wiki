# DATA FORMATS AND TYPES


* [Introdução](./1---DATA-FORMATS-AND-TYPES##introdu%C3%A7%C3%A3o)
* [Extensão](./1---DATA-FORMATS-AND-TYPES#extens%C3%A7%C3%A3o)


***

## Introdução

### Definição

XML (eXtensible Markup Language) é um formato de dados para intercâmbio de documentos na Web. Ele é um padrão definido pela The World Wide Web consortium (W3C). Os dados são organizados de forma hierárquica, independente de plataforma de hardware ou software.

### História

Em meados da década de 1990, o World Wide Web Consortium (W3C) começou a trabalhar em uma linguagem de marcação que combinasse a flexibilidade da SGML com a simplicidade da HTML. O princípio do projeto era criar uma linguagem que pudesse ser lida por software, e integrar-se com as demais linguagens. Sua filosofia seria incorporada por vários princípios importantes:
* Separação do conteúdo da formatação
* Simplicidade e legibilidade, tanto para humanos quanto para computadores
* Possibilidade de criação de tags sem limitação
* Criação de arquivos para validação de estrutura (chamados DTDs)
* Interligação de bancos de dados distintos
* Concentração na estrutura da informação, e não na sua aparência

### Exemplo

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<videogame nome="SNES" ano_lancamento="1990" fabricante="Nintendo">
  <titulo>Super Nintendo Entertainment System</titulo>
  <jogos>
    <jogo desenvolvedora="Nintendo" ano="1990" genero="plataforma">Super Mario World</jogo>
    <jogo desenvolvedora="Kemco" ano="1991" genero="corrida">Top Gear</jogo>
    <jogo desenvolvedora="Square" ano="1992" genero="rpg">Final Fantasy V</jogo>
    <jogo desenvolvedora="Capcom" ano="1993" genero="luta">Mega Man X</jogo>
  </jogos>
  <curiosidades>
    <item>Sucessor do Nintendo Entertainment System (NES).</item>
    <item>Teve forte concorrência com o Mega Drive nos EUA.</item>
    <item>Foi lançado no Brasil em 1993 pela Playtronic.</item>
  </curiosidades>
</videogame >
```

