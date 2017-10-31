### 1 - Requisito:   
Se o conteúdo permitir a inserção de dados por parte do usuário, então, esse deve ter um nome que descreva a sua função.  
**Situação:**  
OK 

### 2 - Requisito:  
Se o conteúdo não textual for meramente decorativo, ou se for utilizado apenas para formatação visual ou se não for   apresentado aos usuários, então deve ser implementado de forma a poder ser ignorado pela tecnologia de apoio.  
**Situação:**  
Na página principal existe uma faixa preta (Baner) muito grande, sem qualquer utilidade e que pode causar problemas com   alguma tecnologia de apoio utilizada por portadores de necessidades especiais além de poder causar confusão em pessoas com 
 problemas de visão (Elas podem achar que não estejam enxergando algo que devia estar ali).

### 3 - Requisito:  
O contraste mínimo é de 4.5:1.  
**Situação:**  
Foi feito um teste na aplicação utilizando a seguinte ferramenta:  
http://www.checkmycolours.com/  
O teste pode ser repetido e o problema identificado.  

### 4 - Requisito:  
Exceto para legendas e texto sob forma de imagem, o texto pode ser redimensionado sem tecnologia de apoio até 200% sem 
 perder conteúdo ou funcionalidade.  
**Situação:**  
O problema com o baner preto indicado no requisito 2 pode causar confusão se o usuário estiver utilizando zoom de 200%.  

### 5 - Requisito:  
Para a apresentação visual de blocos de texto as cores do primeiro plano e do plano de fundo podem ser selecionadas pelo 
 usuário.  
**Situação:**  
Hoje não é possível.  

### 6 - Requisito:  
Para a apresentação visual de blocos de texto, o texto não é justificado.  
**Situação:**  
OK

### 7 - Requisito:  
Para a apresentação visual de blocos de texto o espaçamento entre linhas tem, no mínimo, um espaço e meio nos parágrafos e   o espaçamento entre parágrafos é, no mínimo, 1.5 vezes maior do que o espaçamento entre linhas.  
**Situação:**  
OK

### 8 - Requisito:  
Para a apresentação visual de blocos de texto o texto pode ser redimensionado sem tecnologia de apoio em até 200%, de uma 
 forma que o usuário não necessite efetuar um varrimento horizontal para ler uma linha de texto numa janela em ecrã 
 completo.  
**Situação:**  
OK

### 9 - Requisito:  
Todas as funcionalidades da aplicação devem ficar disponíveis a partir do teclado.  
**Situação:**  
* Não atendido. A navegação na aplicação através do teclado não é possível.  
**Importante**: Na verdade essa navegação até funciona mas é imperceptível ao usuário comum, logo considera-se que não 
 funciona corretamente.  
* É interessante acrescentar recursos em local visível da aplicação quem ajudem usuários com necessidades especiais, por   exemplo: Recurso para aumentar e diminuir o zoom sem precisar necessariamente do mouse para isso (Ctrl + scroll por padrão   ou mesmo o atalho ctrl + e ctrl - que muitos usuários podem não lembrar ou conhecer).  

### 10 - Requisito:  
A aplicação não deve possuir conteúdo de uma forma que se sabe que pode causar convulsões (Flashes por exemplo).  
**Situação:**  
Ao acessar o conteúdo "O Curso" através do menu o usuário é direcionados a uma seção onde o scroll da página não funciona  
 adequadamente e produz um efeito de flashes repetidamente. Muito embora a ocorrência dos flashes esteja sob controle do  
 usuário, esse não é um comportamento adequado.  

### 11 - Requisito:  
A aplicação deve fornecer formas de ajudar os usuários a navegar, localizar conteúdos e determinar o local onde estão.  
**Situação:**  
OK

### 12 - Requisito:  
Deve estar disponível um mecanismo para identificar a forma completa ou o significado das abreviações.  
**Situação:**  
Não atendido. Não existe nenhum meio de identificar o significado de uma abreviação.  

### 13 - Requisito:  
As páginas devem aparecer e funcionar de forma previsível.  
**Situação:**  
OK

### Todos os requisitos acima foram retirados do site:  
Versão em inglês: _https://www.w3.org/TR/WCAG20/_  
Versão traduzida para português: _https://www.w3.org/Translations/WCAG20-pt-PT/_  
