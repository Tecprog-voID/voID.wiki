# Folha de Estilo

Este documento descreve as convenções adotadas para o desenvolvimento do jogo voID.

### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 25/08/2017 | 0.0    | Criação do Documento | Isaque Alves |
| 26/08/2017 | 1.0    | Estrutura de Tópicos   |    Mariana Pícolo    |


------
## Índice

[1. Arquivos Header (.hpp)](#1-Arquivos-Header)  
[2.  Escopo](#2-Escopo)    
- [2.1  Includes](#2.1-Includes)    
- [2.2 Namespaces](#2.2-Namespaces)      
- [2.3 Variáveis Locais](#2.3-Variáveis-Locais)  
- [2.4 Variáveis globais e estáticas (static)](#2.4-Variáveis-Globais)  

[3. Nomenclatura](#3-Nomenclatura)   
- [3.1 Classes e Enums](#3.1-Classes)   
- [3.2 Atributos](#3.2-Atributos)   
- [3.3 Métodos, Funções, Variáveis, Namespaces](#3.3-Métodos-Funções-Variáveis)   
- [3.4 Constantes e Macros](#3.4-Cnstantes-Macros)   
- [3.5 Structs](#3.5-Structs)   
- [3.6 Ponteiros](#3.6-Ponteiros)   

[4. Classes](#4-Classes)   

- [4.1 Ordem de Declaração](#4.1-Ordem-Declaração)   
- [4.2 Construtores e Destrutores](#4.2-Construtores)   
- [4.3 Métodos e Funções](#4.3-Métodos)   

[5. Formatação](#5-Formatação)   

- [5.1 Indentação](#5.1-Indentação)   
- [5.2 Tamanho máximo da linha](#5.2-Tamanho-máximo)   
- [5.3 Operadores](#5.3-Operadores)   
- [5.4 Chaves](#5.4-Chaves)   
- [5.5 Estruturas de Controle (if, switch)](#5.5-Estruturas-de-Controle)   
- [5.6 Estruturas de Repetição (while, for, do-while)](#5.6-Estruturas-de-Repetição)   
- [5.7 Variáveis e Atributos](#5.7-Variáveis-e-Atributos)   
- [5.8 Structs e Enums](#5.8-Structs-e-Enums)   

[6. Comentários](#6-Comentários)   

- [6.1 Comentário de Linha](#6.1-Comentário-de-Linha)   
- [6.2 Comentário de Bloco](#6.2-Comentário-de-Bloco)     
