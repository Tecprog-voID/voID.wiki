# Folha de Estilo

Este documento descreve as convenções adotadas para o desenvolvimento do jogo voID.

### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 25/08/2017 | 0.0    | Criação do Documento | Isaque Alves |
| 26/08/2017 | 1.0    | Estrutura de Tópicos   |    Mariana Pícolo    |


------
## Índice

[1. Arquivos Header](#1-arquivos-header)  
[2. Escopo](#2-escopo)    
- [2.1 Includes](#2-1-includes)    
- [2.2 Namespaces](#2.2-namespaces)      
- [2.3 Variáveis Locais](#2.3-variáveis-locais)  
- [2.4 Variáveis globais e estáticas (static)](#2.4-Variáveis-Globais)  

[3. Nomenclatura](#3-nomenclatura)   
- [3.1 Classes e Enums](#3.1-classes)   
- [3.2 Atributos](#3.2-Atributos)   
- [3.3 Métodos, Funções, Variáveis, Namespaces](#3.3-Métodos-Funções-Variáveis)   
- [3.4 Constantes e Macros](#3.4-Cnstantes-Macros)   
- [3.5 Structs](#3.5-Structs)   
- [3.6 Ponteiros](#3.6-Ponteiros)   

[4. Classes](#4-classes)   

- [4.1 Ordem de Declaração](#4.1-Ordem-Declaração)   
- [4.2 Construtores e Destrutores](#4.2-Construtores)   
- [4.3 Métodos e Funções](#4.3-Métodos)   

[5. Formatação](#5-formatação)   

- [5.1 Indentação](#5.1-Indentação)   
- [5.2 Tamanho máximo da linha](#5.2-Tamanho-máximo)   
- [5.3 Operadores](#5.3-Operadores)   
- [5.4 Chaves](#5.4-Chaves)   
- [5.5 Estruturas de Controle (if, switch)](#5.5-Estruturas-de-Controle)   
- [5.6 Estruturas de Repetição (while, for, do-while)](#5.6-Estruturas-de-Repetição)   
- [5.7 Variáveis e Atributos](#5.7-Variáveis-e-Atributos)   
- [5.8 Structs e Enums](#5.8-Structs-e-Enums)   

[6. Comentários](#6-comentários)   

- [6.1 Comentário de Linha](#6.1-Comentário-de-Linha)   
- [6.2 Comentário de Bloco](#6.2-Comentário-de-Bloco) 

---    


## 1. Arquivos Header

Todo arquivo .cpp deve ter um .hpp correspondente, com mesmo nome. Ambos devem ter o nome da classe a qual eles implementam.

Exemplo:

Nome da Classe: 
```C++
class Player : public Object   
```

Nome dos Arquivos:   
```C++
player.cpp

player.hpp
```     


## 2. Escopo
### 2.1  Includes

##### Ordem dos includes:   
Header do arquivo fonte;   
Bibliotecas da engine;    
Bibliotecas específicas do jogo;    
Bibliotecas padrões do C/C++   

Entre cada grupo de includes acima, deverá ser pulada uma linha.   
Os nomes dos includes das bibliotecas padrões do C/C++ deve estar entre os caracteres “<” e “>”. Os demais deverão estar entre aspas duplas.    

Exemplo:

``` c++
#include "Engine/GameObject.h"  
#include "Engine/SceneManager.h"
#include "Engine/Scene.h"
#include "Engine/Timer.h"

#include "Globals/EngineGlobals.h"

#include <math.h>
#include <vector>
```

### 2.2 Namespaces

Os namespaces devem ser usados ​​sempre que possível.   
Namespaces sempre devem ser nomeados.

Exemplo:

``` c++
using namespace std;
```


### 2.3 Variáveis Locais

Variáveis globais devem ser evitadas ao máximo.  
As variáveis devem ser declaradas o mais próximo do seu uso possível.   
Todas as variáveis devem ser inicializadas.  

Exemplo:

``` c++
int m_framesQuantity = 0;
int m_currentFrame = 0;
int m_framesPerSecond = 12;
bool m_isPlaying = false;
bool m_hasExitTime = false;
```

### 2.4 Variáveis globais e estáticas (static)

Variáveis estáticas devem ser usadas somente quando necessário devido a seus riscos de variações e mau uso ao longo do código, quando não utilizada como constante (const).

Exemplo:
``` c++
static MenuController *m_instance;
```

[Início](#Índice)