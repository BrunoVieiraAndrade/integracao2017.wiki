## Descrição
Planejamento preliminar da proposta de solução para execução das etapas de desenvolvimento do software requerido na disciplina.

## Estratégia preliminar
Nesta seção encontra-se a estratégia preliminar de desenvolvimento do software:

Problema: Usuário digita o nome de um tópico do SWEBOK, e espera que a aplicação retorne as disciplinas do curso de engenharia de software (Conforme projeto pedagógico de curso) relacionadas com esse tópico.

Estratégia preliminar: A ideia é utilizar JavaScript objects na forma de um dicionário do tipo (Key, value), onde a key é um padrão de uma expressão regular e o value é uma lista de disciplinas relacionadas com a chave em questão. Vamos colocar um exemplo para ilustrar melhor a ideia.

Vamos adotar apenas os seguintes conjuntos de Tópicos com disciplinas relacionadas para nosso exemplo:  
Tópico - Requisitos de Software: Disciplinas: Requisitos de Software  
Tópico - Construção de Software: Disciplinas: Introdução a programação, Algoritmos e estruturas de dados, Programação Orientada a Objetos, Construção de Software  
Tópico - Fundamentos da Computação: Disciplinas: Introdução a programação, Sistemas Operacionais, Redes de computadores   

Nosso dicionário estará preenchido da seguinte maneira:  
var dicionario = {“(requisit)+”: {“Requisito de Software”},   
   “(construç)+”: {“Introdução a programação”, “Algoritmos e estrutura de dados”, “Programação Orientada a objetos”, “Construção de Software”},  
    “(computaç)+”: {“Introdução a programação”, “Sistemas Operacionais”, “Redes de computadores”}}    
 
Agora digamos que o usuário digite na busca REQUISITOS DE SOFTWARE;  

O algoritmo pega a palavra de busca;  

É executado um foreach no dicionário e para cada iteração a palavra de busca é testada no padrão da expressão regular (Key do dicionário) utilizando RegExp.test().  
Para cada retorno positivo do RegExp.test() é retornado a lista de disciplinas relacionadas com a palavra de busca.   

Na palavra de busca do nosso exemplo seria retornada apenas uma disciplina “Requisito de Software”.  

**IMPORTANTE:** Essa é uma ideia inicial. Ideias, alterações e/ou melhorias não só são bem vindas como é certo que acontecerão.  
Essa estratégia contempla APENAS o problema da busca, não foi detalhada nenhuma estratégia para o resto da aplicação, como ela vai exibir as informações, layouts, etc.  


## Infraestrutura
As ferramentas e bibliotecas utilizadas na solução estarão definidas aqui, assim como uma breve descrição das mesmas.

### Github
Um repositório de controle de versão na web usado para hospedar o código do software em desenvolvimento.

### Github Pages
Um serviço na web que oferece a plataforma para hospedagem de sites pessoais ou para projetos diretamente no Github. É principalmente voltado para a criação de sites estáticos, porém é possível torná-los dinâmicos com a utilização de serviços externos.

### SmartGit
Uma ferramenta que fornece uma interface gráfica para repositórios Git com suporte a Windows, Mac e Linux, evitando a necessidade de invocar comandos através do console.

### WebStorm
Ambiente de Desenvolvimento Integrado (IDE) voltado para web com suporte a diversas tecnologias como JavaScript, HTML, CSS.

### Visual Studio Code
Editor de texto voltado para codificação com suporte a diversas tecnologias como JavaScript, HTML, CSS. Utilizado neste projeto como alternativa para o WebStorm.

### jQuery
Biblioteca JavaScript para simplificar o processo de desenvolvimento com JavaScript.

### Materialize
Framework CSS moderno e responsivo baseado nos princípios do Material Design da Google.

### Bootstrap
Biblioteca de HTML, CSS e JavaScript voltado para o desenvolvimento de projetos responsivos e com suporte a dispositivos móveis.

