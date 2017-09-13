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
**String** Website  (Opcional, caso exista)  

## Tópico da Ementa
**String** Nome  
**String** Descrição  
**Tópico do Swebok** tópicosRelacionados[]  

## Livro
**String** Título  
**String** Autor  
**String** Editora (Opcional)  
**int** Ano (Talvez Opcional)  
**int** Edição (Talvez Opcional)  

## Capítulo do Swebok  
**String** nome  
**String** descrição básica  
**Tópico do Swebok** tópicos do swebok[]  

## Tópico do Swebok  
**String** nome  
**String** descrição básica  
**Sub-Tópico do Swebok** sub-tópicos[]  

## Sub-Tópico do Swebok  
**String** nome  
**String** descrição básica  
**String** descrição do tópico completa, ou seja, todo o texto do tópico  



