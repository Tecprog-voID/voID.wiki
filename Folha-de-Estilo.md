

Este documento descreve as convenções da linguagem C++, que serão adotadas para o desenvolvimento do jogo voID.


## Índice

### [1. Arquivos Header](https://github.com/Tecprog-voID/voID/wiki/1.-Arquivos-Header)
### [2. Escopo](https://github.com/Tecprog-voID/voID/wiki/2.-Escopo)
- #### [2.1 Includes](https://github.com/Tecprog-voID/voID/wiki/2.-Escopo#21-includes)
- #### [2.2 Namespaces](https://github.com/Tecprog-voID/voID/wiki/2.-Escopo#22-namespaces)
- #### [2.3 Variáveis Locais](https://github.com/Tecprog-voID/voID/wiki/2.-Escopo#23-vari%C3%A1veis-locais)
- #### [2.4 Variáveis globais e estáticas (static)](https://github.com/Tecprog-voID/voID/wiki/2.-Escopo#24-vari%C3%A1veis-globais-e-est%C3%A1ticas-static)  
### [3. Nomenclatura](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura)
- #### [3.1 Classes e Enums](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#31-classes-e-enums)   
- #### [3.2 Atributos](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#32-atributos)  
- #### [3.3 Métodos, Funções](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#33-m%C3%A9todos-fun%C3%A7%C3%B5es)
- #### [3.4 Variáveis](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#34-vari%C3%A1veis)
- #### [3.5 Namespaces](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#35-namespaces)   
- #### [3.6 Constantes e Macros](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#36-constantes-e-macros)   
- #### [3.7 Structs](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#37-structs)   
- #### [3.8 Ponteiros](https://github.com/Tecprog-voID/voID/wiki/3.-Nomenclatura#38-ponteiros)
### [4. Classes](https://github.com/Tecprog-voID/voID/wiki/4.-Classes)   
- #### [4.1 Ordem de Declaração](https://github.com/Tecprog-voID/voID/wiki/4.-Classes#41-ordem-de-declara%C3%A7%C3%A3o)   
- #### [4.2 Construtores e Destrutores](https://github.com/Tecprog-voID/voID/wiki/4.-Classes#42-construtores-e-destrutores)   
- #### [4.3 Métodos e Funções](https://github.com/Tecprog-voID/voID/wiki/4.-Classes#43-m%C3%A9todos-e-fun%C3%A7%C3%B5es) 
### [5. Formatação](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o)  
- #### [5.1 Indentação](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#51-indenta%C3%A7%C3%A3o)   
- #### [5.2 Tamanho máximo da linha](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#52-tamanho-m%C3%A1ximo-da-linha)   
- #### [5.3 Operadores](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#53-operadores)   
- #### [5.4 Chaves](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#54-chaves)   
- #### [5.5 Estruturas de Controle (if, switch)](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#55-estruturas-de-controle-if-switch)   
- #### [5.6 Estruturas de Repetição (while, for, do-while)](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#56-estruturas-de-repeti%C3%A7%C3%A3o-while-for-do-while)   
- #### [5.7 Variáveis e Atributos](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#57-vari%C3%A1veis-e-atributos)   
- #### [5.8 Structs e Enums](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#58-structs-e-enums)
- #### [5.9 Métodos](https://github.com/Tecprog-voID/voID/wiki/5.-Formata%C3%A7%C3%A3o#59-m%C3%A9todos)   
### [6. Comentários](https://github.com/Tecprog-voID/voID/wiki/6.-Coment%C3%A1rios) 
- #### [6.1 Comentário de 1 Linha](https://github.com/Tecprog-voID/voID/wiki/6.-Coment%C3%A1rios#61-coment%C3%A1rio-de-1-linha)   
- #### [6.2 Comentário de 2 ou Mais Linhas](https://github.com/Tecprog-voID/voID/wiki/6.-Coment%C3%A1rios#62-coment%C3%A1rio-de-2-ou-mais-linhas)   
- #### [6.3 Comentário de Arquivo](https://github.com/Tecprog-voID/voID/wiki/6.-Coment%C3%A1rios#63-comentário-de-arquivo)
- #### [6.4 Comentário de Função/Procedimento](https://github.com/Tecprog-voID/voID/wiki/6.-Coment%C3%A1rios#64-comentário-de-funçãoprocedimento)    
- #### [6.5 Comentário de Variável](https://github.com/Tecprog-voID/voID/wiki/6.-Coment%C3%A1rios#65-coment%C3%A1rio-de-vari%C3%A1vel)
- #### [6.6 Comentário de Parágrafo de Código](https://github.com/Tecprog-voID/voID/wiki/6.-Coment%C3%A1rios#66-coment%C3%A1rio-de-par%C3%A1grafo-de-c%C3%B3digo)
---    