# Folha de Estilo

Este documento descreve as convenções da linguagem C++, que serão adotadas para o desenvolvimento do jogo voID.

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


## 1. Arquivos ```Header```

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
#include "Engine/GameObject.hpp"  
#include "Engine/SceneManager.hpp"
#include "Engine/Scene.hpp"
#include "Engine/Timer.hpp"

#include "Globals/EngineGlobals.hpp"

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

### 2.4 Variáveis globais e estáticas (```static```)

Variáveis estáticas devem ser usadas somente quando necessário devido a seus riscos de variações e mau uso ao longo do código, quando não utilizada como constante (```const```).

Exemplo:
``` c++
static MenuController *m_instance;
```

[Início](#Índice)

## 3. Nomenclatura
### 3.1 Classes e Enums
A Nomenclatura deve seguir o padrão "CamelCase" para Classes e Enums. Nomes de classes devem ser compostos por substantivos.
	
Exemplo:
``` c++
class CentralLightScript1
``` 

### 3.2 Atributos
Para atributos, o padrão adotado deve ser o "lowerCamelCase"com o uso do prefixo “m_” antes do nome da variável.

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
	
Para variáveis, o padrão usado deve ser o "snake_case". 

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

[Início](#Índice)

## 4. Classes

Classes devem possuir métodos e atributos condizentes com o que seu nome especifica.

### 4.1 Ordem de Declaração
As primeiras declarações devem ser de Construtores e Destrutores, logo depois os atributos, seguidos dos métodos.
As declarações devem vir na ordem do mais aberto (```public```) para o mais fechado (```private```), no contexto de encapsulamento. ```Public``` antes de ```protected```, ```protected``` antes de ```private```. Sempre com uma quebra de linha separando-as.
	
Exemplo:
``` c++
	class Animation : public Component {
public:

    Animation(GameObject *owner, Image *image, bool playOnStart = false);
    inline void SetHasExitTime(bool condition) { m_hasExitTime = condition; };
    inline void SetFramesPerSecond(int frames) { m_framesPerSecond = frames; };
    inline Frame *GetCurrentFrame() { return m_frames[m_currentFrame]; };
    void ComponentUpdate() override;
    void Start() override;
    void SetPlaying(bool condition);
    void SetLoop(bool condition);
    void SetFlip(bool horizontal, bool vertical);
    void AddFrame(Frame *frame);
    void DrawCurrentFrame();
    std::string GetComponentName() override { return "Animation"; };
    bool IsPlaying(){return m_isPlaying;}

private:

    int m_framesQuantity = 0;
    int m_currentFrame = 0;
    int m_framesPerSecond = 12;
    bool m_isPlaying = false;
    bool m_hasExitTime = false;
    bool m_loop = false;
    bool m_verticalFlip = false;
    bool m_horizontalFlip = false;
    Uint32 m_lastDraw = 0;
    std::vector<Frame *> m_frames;
    Image *m_image = nullptr;
};
```

## 4.2 Construtores e Destrutores
Construtores devem sempre ser definidos em cada classe.  
Apenas destrutores virtuais sao permitidos, quando necessários.

.hpp

``` c++
Animation(GameObject *owner, Image *image, bool playOnStart = false);

~Animation( ); 
```
.cpp
``` c++
Animation::Animation(GameObject *owner, Image *image, bool playOnStart) : Component(owner, C_DRAW) { }
```

### 4.3 Métodos e Funções

Os métodos devem possuir as funcionalidades características de sua nomenclatura. Eles devem ser separados de outras declarações da classe por linhas em branco antes e depois, formando parágrafos.

[Início](#Índice)

## 5. Formatação
## 5.1 Indentação
	
Para indentação será usado o padrão de tabulação de 4 espaços.
``` c++
CameraSystem::CameraSystem() {
    this->cameraSpeed=32;
}
```

## 5.2 Tamanho máximo da linha
Deve ser evitado ultrapassar o limite de 80 caracteres por linha.  
Para quebras de linha, em casos de expressões muito grandes, deve-se usar os seguintes princípios:

- Quebrar após vírgula;  

``` c++
int result;
result = SDL_RenderCopyEx(SDLSystem::GetInstance()->GetRenderer(),
    img->GetTexture(), img->GetRect(), &dest,
    img->GetRotationAngle(),
    img->GetSDLPivot(),
    img->GetSDLFlip() );

if (result < 0) {
    ERROR(SDL_GetError());
}
```

- Quebrar antes de operadores;

``` c++
if(((posR1.m_x <= (posR2.m_x + r2->GetWidth())) && ((posR1.m_x + r1->GetWidth())>=posR2.m_x)) 
&& ((posR1.m_y <=(posR2.m_y + r2->GetHeight())) && ((posR1.m_y + r1->GetHeight())>=posR2.m_y)) 
&& (r1->m_owner->active) && (r2->m_owner->active))
  collision=true;
```

### 5.3 Operadores
Para operadores deve-se dar um espaço antes e um depois.

Exemplo:
``` c++
worldCamera_y = worldCamera_y - speed;
```

### 5.4 Chaves
Deve-se usar chaves sempre que for possível, mesmo em situações em que a linguagem permita que não seja usada.  
As chaves devem ser abertas na mesma linha do término da expressão ou declaração, após um espaço, e deve ser fechada uma linha abaixo do bloco de instruções:  

Exemplo:
``` c++
CameraSystem::CameraSystem() {
this->cameraSpeed = 32;
}
```

### 5.5 Estruturas de Controle (```if, switch```)	 	 	
Em uma estrutura de controle, deve-se ter 1 espaço entre operadores condicionais e condições, e entre a chave de abertura:

Exemplo:
``` c++
if (!m_instance) {
m_instance = new AudioController();
}
```
O ```else``` deve estar separado com 1 espaço antes e depois e sua chave de abertura deve estar na mesma linha.

Exemplo:
``` c++
if (m_is_music) {
    Mix_PlayMusic(m_music, loops);
} else {
    Mix_PlayChannel(channel, m_sound, loops);
}
```

### 5.6 Estruturas de Repetição (```while, for, do-while```)	
Mesmo que seja um ```for``` de uma linha, é preciso abrir sempre as chaves. O mesmo vale para o ```if```. 

``` c++
if (result < 0) {
    ERROR(SDL_GetError());
}
```
- Nos parâmetros do laço ```for```, deve-se ter 1 espaço após os ponto e vírgulas.

``` c++
for (int i = 1; i < 5; i++) {
    std::string tentacleName = "FirstBossAttack" + std::to_string(i);
```

- Em um ```for``` baseado em um intervalo, deve-se ter 1 espaço antes e depois dos dois pontos.   

``` c++
for (auto result : m_aMap) {
    if (result.first == name) {
        result.second->SetPlaying(true);
    } else {
        result.second→SetPlaying(false);
    }
}
```

### 5.7 Variáveis e Atributos

### 5.8 Structs e Enums

## 6. Comentários
### 6.1 Comentário de Linha
Para comentários de uma única linha devem ser utilizadas barras duplas.

Exemplo:
``` c++
// image handling
```
### 6.2 Comentário de Bloco
Para comentários de duas ou mais linhas, devem ser utilizadas a barra com o asterisco.  

Exemplo: 
``` c++
/*auto map = new GameObject("Map", new Vector(-5250 ,-5000),10500,10500);
  // Renderer
  auto mapImage = new Image("assets/world.png", 0, 0, 3500, 3500);
  auto mapRenderer = new Renderer(map, mapImage);
  */
```