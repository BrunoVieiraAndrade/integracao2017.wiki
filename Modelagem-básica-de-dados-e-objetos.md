--Objetos em caixa alta (h2), tipo do objeto em negrito, atributos e comentários texto normal


## Disciplina  
**String** Nome  
**Regex** regex[] (o(s) regex(s) são ocultos ao usuário)  
**int** Período  
**int** Carga Horária  
**TipoDeMatéria** tipo  
**Boolean** Obrigatória  
**Unidade** unidade  
**Disciplina** pré-requisitos[]  
**Tópico da Ementa** tópicos[]  
**Livro** bibliografia[]  

## Regex
**String** expressão  
**Regex** regexesRelacionados[] (possível implementação)

## TipoDeMatéria  
**String** Tipo_ID (NC, NE, NL)  
**String** Tipo_Nome (Núcleo Comum, Núcleo Específico, Núcleo Livre)  
**String** Descrição (Descrição de como funciona o tipo de disciplina específico)  

## Unidade  
**String** Abreviação(INF, IME, etc)  
**String** Nome(Instituto de informática, etc)  
**String** Descrição  
**String** Website  

## Tópico da Ementa
**String** Nome  
**String** Descrição  
**Tópicos do Swebok** tópicosRelacionados[]  

## Bibliografia
**Livro** livros[]

## Livro
**String** Título  
**String** Autor  
**String** Editora (Opcional)  
**int** Ano (Talvez Opcional)  
**int** Edição (Talvez Opcional)  



