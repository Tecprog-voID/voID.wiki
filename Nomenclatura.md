## Índice

- [3.1 Classes e Enums](#3.1-classes)   
- [3.2 Atributos](#3.2-Atributos)   
- [3.3 Métodos, Funções, Variáveis, Namespaces](#3.3-Métodos-Funções-Variáveis)   
- [3.4 Constantes e Macros](#3.4-Cnstantes-Macros)   
- [3.5 Structs](#3.5-Structs)   
- [3.6 Ponteiros](#3.6-Ponteiros)
---

## 3. Nomenclatura
### 3.1 Classes e Enums
A Nomenclatura deve seguir o padrão "CamelCase" para Classes e Enums. Nomes de classes devem ser compostos por ao menos um substantivo.
	
Exemplo:
``` c++
class CentralLightScript1
``` 

### 3.2 Atributos
Para atributos, o padrão adotado deve ser o "lowerCamelCase" com o uso do prefixo “m_” antes do nome da variável.

Exemplo:
``` c++
bool m_horizontalFlip = false;
bool m_verticalFlip = false;
double m_rotation = 0;
```

### 3.3 Métodos, Funções

Para métodos e funções, o padrão usado deve ser o "CamelCase". Métodos e Funções devem conter pelo menos um verbo e um substantivo, e não possuem espaço.

``` c++
public:
void FixedComponentUpdate() override;
void Start() override;
```

### 3.4 Variáveis
	
Para variáveis, o padrão usado deve ser o "lowerCamelCase". 

``` c++
int number;
``` 

### 3.5 Namespaces
	
Para namespaces, o padrão usado deve ser o "snake_case". 

``` c++
using namespace std;
```

### 3.6 Constantes e Macros
Para constantes e macros deverá ser usado o "SCREAMING_SNAKE_CASE" com dois underlines antes e após o nome das variáveis, exceto em parâmetros que deve ser adotado o estilo "snake_case".

Exemplo: identificador de importação de bibliotecas padrão para constantes
``` c++
#ifndef __SHAPES__
#define __SHAPES__
```

### 3.7 Structs
Em structs será usado "snake_case" e o mesmo deverá ser acompanhado de um ```  typedef```.

Exemplo:
``` c++
typedef struct {
    float x, y;
    float radius;
} Circle;
```

### 3.8 Ponteiros
Na declaração de ponteiros, deve-se usar o asterisco junto ao nome da variável, e deve seguir o modelo "snake_case".

Exemplo:
``` c++
Image *m_image = nullptr;
Vector *m_position = nullptr;
```
