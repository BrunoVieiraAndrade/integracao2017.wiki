![](https://github.com/BrunoVieiraAndrade/integracao2017/blob/master/Prototipos/Estrat%C3%A9gia%20preliminar.png)
# Descrição
Nesta página está contida a atividade supervisionada referente à Aula 5 do dia 29 de agosto de 2017. O propósito dessa atividade é de refinar as ideias da estratégia preliminar, tornando-a mais específica e menos vaga.

# Refinamento da estratégia
## 1. Aplicação Web
A aplicação será acessível pelo browser (navegador de internet) que será responsável pela interpretação dos códigos que serão escritos utilizando HTML, CSS e JavaScript. A aplicação estará disponível através de um link específico e hospedada no servidor do GitHub pages, sendo provida pelo servidor HTTP do serviço mencionado.

## 2. Tecnologias da aplicação
As tecnologias a serem empregadas neste projeto será o HTML, CSS e o JavaScript. Adicionalmente, serão instaladas bibliotecas e frameworks específicos para auxiliar na melhoria do desenvolvimento, usabilidade, experiência de usuário, responsividade, etc.

Entre as bibliotecas e frameworks que poderão vir a serem empregados no projeto estão: jQuery, BootStrap, Materialize, entre outras.

## 3. Link da aplicação
A aplicação será acessível por um navegador de internet através do seguinte link: https://brunovieiraandrade.github.io/integracao2017/

## 4. Design e estilo do site
A estrutura do site será construída com a utilização da tecnologia HTML, enquanto que o design e padrões de cores será utilizado o CSS. Além disso, para lidar com efeitos e melhorias de experiência de usuário, será utilizado o JavaScript. Boa parte desse trabalho, será suprida por bibliotecas e frameworks tais como: Bootstrap e Materialize.

## 5. Serviços remotos
Este projeto não inclui como proposta a utilização de quaisquer serviços remotos, exceto aqueles responsáveis pelo fornecimento de conteúdo, tais como: vídeo e imagens, como os serviços  Content Delivery Network (CDNs) e caso previamente aceitos pelo patrocinador do projeto.

## 6. Download do Projeto Pedagógico do BES
A aplicação é referente ao projeto pedagógico do Bacharelado de Engenharia de Software (BES), onde estarão contidas as informações desse projeto. No entanto, também estará disponibilizado na página inicial, um botão permitindo que o usuário realize o download do Projeto Pedagógico para que este obtenha uma versão local do arquivo.

## 7. Conteúdo do site
O conteúdo da aplicação web terá como foco principal o Projeto Pedagógico do Bacharelado de Engenharia de Software, dividido em áreas que contemplem e estejam de acordo com o SWEBOK na versão 3.0. 

É importante frisar, que assim como o Projeto Pedagógico, o conteúdo do site também será estático e não deverá conter horário de aulas, turmas e similares.

Além disso, todo o conteúdo do Projeto Pedagógico deverá estar contido na aplicação web.

## 8. Conteúdos adicionais
Poderão ser utilizadas informações adicionais de fontes secundárias, desde que estas estejam relacionadas com a proposta do Projeto Pedagógico. Essas informações deverão ser úteis para o leitor, podendo por exemplo: facilitar a leitura do Projeto Pedagógico, auxiliar na compreensão do mesmo ou mesmo ampliar a quantidade de informações sobre uma determinada área do Projeto Pedagógico.   

## 9. Recursos visuais e dinâmicos  
Será utilizada a biblioteca D3.js Data Driven Documents, exatamente pela facilidade que ela oferece em manipular dados de forma gráfica. A ideia é conseguir converter o máximo do conteúdo do Projeto Pedagógico em componentes gráficos mais amigáveis e de fácil navegação.  

## 10. Vídeos e/ou áudios    
Poderão ser usados vídeos que auxiliarão no melhor entendimento sobre o bacharelado em Engenharia de Software que foram produzidos pelo programa (Faz o Quê) transmitido pela  tv UFG.   
Segue alguns links de vídeos relacionados ao bacharelado em Engenharia de Software:    
 https://www.youtube.com/watch?v=BfzrAIHGbDU   
https://www.youtube.com/watch?v=Bvwl2mjA2S8   
https://www.youtube.com/watch?v=DHVgEC1uuL4     

## 11. Navegar pela estrutura de cada disciplina  
Será utilizado um recurso dinâmico que apresentará todas as disciplinas em forma de gráfico onde receberá a estrutura conforme o Projeto Pedagógico determina. Ao selecionar a disciplina desejada será possível navegar por toda a estrutura dessa disciplina, incluído:  ementa (composta por tópicos), bibliografia e condições mínimas e pré-requisitos existente com outra disciplina. A cada item selecionado da disciplina a aplicação mostrará o conteúdo do item selecionado, por exemplo, ao escolher o item ementa, deve ser apresentado toda a ementa da disciplina em forma de tópicos.      
 
## 12.  Localização de informação
Para atender esse requisitos, a principio a aplicação utilizará JavaScript objects na forma de um dicionário do tipo (Key, value), onde a key é um padrão de uma expressão regular e o value é uma lista de disciplinas relacionadas com a chave em questão.    


# Estratégia Preliminar de Interface com Usuário  

Conforme requisitos, todo o conteúdo do Projeto Pedagógico deve estar disponível na aplicação WEB que será construída.  
Um dos grandes desafios é conseguir apresentar esse conteúdo de forma simples e “fácil de consumir” (É o objetivo do projeto).  

O documento é bastante extenso e primeiramente a ideia é dividir todo o conteúdo em grupos menores que serão aninhados em  
um menu (Layout ainda para definir). Abaixo segue uma divisão preliminar:  
**GRUPO 1**  
1 – Contexto, 2 – Exposição de motivos, 3 - Objetivo  
 
**GRUPO 2**  
4 - Expectativa da formação do profissional, 5 - Princípios norteadores  
 
**GRUPO 3**  
7 - Política e gestão de estágio não obrigatório, 8 - Trabalho de conclusão do curso TCC, 9 - Integração, ensino, pesquisa e extensão   

**GRUPO 4**  
6 - Núcleo docente estruturante (NDE), 10 - Avaliação do processo de ensino e aprendizagem, 11 - Avaliação do projeto de curso, 12 - Política de qualificação  
 
**GRUPO 5**  
13 - Requisitos legais e normativos  
 
**GRUPO 6**  
14 - Estrutura curricular, 15 - Disciplinas obrigatórias, 16 - Disciplinas optativas, 17 - Disciplinas específicas de engenharia de software  
O nome de cada grupo assim como a validação dos seus componentes **será feita na próxima aula com todos os integrantes juntos.**  

4 - As disciplinas serão apresentadas conforme fluxo sugerido no Projeto pedagógico para cara semestre.  
5 - Quando clicar sobre o componente de uma disciplina será aberto outro componente com os detalhes dessa disciplina (Carga horária, Pré-requisitos, Núcleo, Período sugerido, Onde é oferecida, Se é obrigatória e a ementa). Na parte da ementa, caso o usuário selecione a ementa, cada tópico terá um link que ao clicar exibe o tópico ou os tópicos principais correspondentes no Swebok.  
6 - Também acima das disciplinas (Próximo aos filtros), terá um campo de busca onde o usuário poderá digitar alguma palavra chave para filtrar as disciplinas que estão sendo exibidas.  
  
Biblioteca adotada:  
Será utilizada a biblioteca D3.js Data Driven Documents, exatamente pela facilidade que ela oferece em manipular dados de forma gráfica. A ideia é conseguir converter o máximo do conteúdo do Projeto Pedagógico em componentes gráficos mais amigáveis e de fácil navegação.  

