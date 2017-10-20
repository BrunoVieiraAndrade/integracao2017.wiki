### O Problema
Para executar buscas na aplicação utilizamos o Fuse JS (http://fusejs.io/) uma biblioteca de busca javascript.
O problema que encontramos foi, nessa estratégia não consideramos os sinônimos das palavras, logo, não atendemos por completo o requisito 12 e também não consideramos na busca ainda, o SWEBOK, logo, não atendemos por completo o requisito 13.

### Acerca das possibilidades
A ideia para resolver esse problema é a seguinte:  
Hoje nossos objetos JSON estão padronizados (Disciplinas serão padronizadas para se igualar aos outros) e possuem a seguinte estrutura:
{
  "id": "",
  "titulo": "",
  "url": "",
  "resumo": "",
  "conteudo": "",
  "subtopicos": [
                 {
		   "tipo": "",
		   "titulo": "",
		   "conteudo": ""
		 }
		]
}

O algoritmo de busca está programado para levar em consideração o título, o resumo, o conteúdo e o título, tipo e conteúdo de cada tópico.  
Uma opção para a busca seria dividi-la em passos, onde:  
**1º passo -** Utiliza alguma biblioteca para buscar todos os sinônimos da palavra buscada e guarda em uma lista de busca;  
**2º passo -** Para cada palavra na lista de busca executa a busca utilizando o Fuse e guarde os resultados;  
**3º passo -** Executa a busca no arquivo JSON do SWEBOK (Hoje separado) e guarda os resultados (Desconsiderando repetidos);  

### A proposta
O problema dessa solução é performance ruim e impacto na arquitetura já bem estruturada da aplicação.  
A proposta portanto é a seguinte:  
**1º passo -** Vamos acrescentar mais um atributo no nosso objeto JSON padrão que será "ComplementoDeBusca" que será do tipo array de string;  
**2º passo -** Inserir nesse novo array de cada objeto de cada arquivo JSON cada tópico do SWEBOK relacionado a esse objeto. Por exemplo, o objeto JSON da disciplina "Introdução a programação" teria no seu array "ComplementoDeBusca" os valores ["Construção de Software", "Fundamento da computação"].   
**3º passo -** Esse passo é sem dúvida o mais trabalhoso, mas vai ser feito apenas uma vez. Para cada objeto JSON de cada arquivo serão extraídos TODOS os sinônimos de cada palavra e essa lista de sinônimos será adicionada, também, no array "ComplementoDeBusca".  
**4º Passo -** Ajustar o algoritmo de busca para considerar além de todos os atributos que já considera esse novo atributo "ComplementoDeBusca".  

### Conclusão
Pronto, dessa forma o impacto no que já está funcionando é mínimo e o ganho de performance é ótimo comparado a outra opção.  
### Importante:  
A estratégia para extrair o sinônimo de cada palavra é irrelevante de se discutir aqui visto que, o importante é que os objetos tenham essa lista independentemente de como ela foi obtida.
