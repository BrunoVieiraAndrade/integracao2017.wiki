### Problema
Segundo o documento contendo os requisitos necessários no projeto, estipula-se que é necessário considerar na busca, os sinônimos das palavras buscadas. Atualmente, a busca (realizada pela biblioteca Fuse.js do JavaScript) desconsidera os sinônimos e dessa forma os requisitos 12 e 13 não estão sendo atendidos por completo.

### Possibilidade
Com a finalidade de atender aos requisitos, há a proposta da Estratégia de Busca 1 que possui a finalidade de adicionar uma nova chave nos arquivos JSON chamada "ComplementoDeBusca" e conterá uma lista contendo todos os sinônimos das palavras das principais chaves de cada objeto JSON. Mais detalhes podem ser vistos na página da estratégia.

Em teste realizado em um pequeno objeto JSON, estimou-se que houve uma média de 4 sinônimos para cada palavra contida no objeto, ou seja, a cada palavra, serão adicionadas 4 novas palavras na chave "ComplementoDeBusca", aumentando em no mínimo 4 vezes o tamanho da busca.

Essa abordagem com certeza permitiria atender aos requisitos devido a estaticidade do conteúdo, que não pretende se alterar no escopo desse projeto, porém 2 problemas poderiam ocorrer:
1. Todo o projeto pedagógico já precisa estar mapeado em arquivos JSON e caso o conteúdo dos objetos JSON fossem modificados, seria necessário gerar novamente os sinônimos.
2. Teria um impacto direto na performance da busca, que teria uma quantidade 4 vezes superior de palavras para buscar.

### Proposta
Como proposta para resolver este problema, pode-se tornar os sinônimos mais dinâmicos, então o processo seria o seguinte: 

**1º passo -** O usuário deve inserir o termo na caixa de busca e clicar no botão de buscar. Exemplo de busca: "projeto de integração" 

**2º passo -** Esse texto seria então quebrado em palavras e incluídos em um array de strings. Exemplo: ["projeto", "de", "integração"]   

**3º passo -** Com a finalidade de otimizar a performance, seriam desconsiderados palavras menores de 3 letras no array. Exemplo: ["projeto", "integração"]

**4º passo -** Deve-se limpar a string para remover caracteres especiai, tais como: números, ç, â, ã, õ, etc. Exemplo: ["projeto", "integracao"]

**5º Passo -** Para cada palavra contida no array, seria realizada uma requisição a um site contendo informações de sinônimos, tais como: https://www.sinonimos.com.br com a palavra na url. Exemplo: https://www.sinonimos.com.br/projeto/

**6º Passo -** Seria feito um parse na página usando a biblioteca Cheerio.js a fim de obter todos os sinônimos contidos nela, em forma de array. Exemplo: ["planeamento", "programa", "debuxo", "esboço"...]

**7º Passo -** Com cada palavra contida no array, será realizado a busca no Fuse.js, que retornará os resultados que serão inclusos nos resultados da busca.

**Passos opcionais:**

* Após o passo 6, pode-se salvar em um objeto JSON a chave da palavra pesquisada e o array retornado pela biblioteca Cheerio.js de forma a criar um cache local e evitar requisições desnecessárias nos sites contendo os sinônimos. Exemplo:

 {

   "projeto": ["planeamento", "programa", "debuxo", "esboço"...]

 }

* Após o passo 4, caso o passo opcional descrito acima tenha sido adotado, pode-se olhar no cache local se já contém a palavra lá e assim evitar requisições de novos sinônimos do site externo.

### Conclusão
Esta nova estratégia propiciaria uma estratégia de busca mais dinâmica, com um cache local que evitaria novas requisições e adicionaria termos mais relacionados com as buscas sendo realizadas (supondo que os usuários utilizassem termos mais relacionados ao projeto pedagógico e SWEBOK), além disso, reduziria o esforço da busca realizada pelo Fuse.js, reduziria o peso nos JSONs e otimizaria a performance de toda a aplicação.