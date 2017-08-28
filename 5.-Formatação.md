## Índice    
- [5.1 Indentação](#5.1-Indentação)   
- [5.2 Tamanho máximo da linha](#5.2-Tamanho-máximo)   
- [5.3 Operadores](#5.3-Operadores)   
- [5.4 Chaves](#5.4-Chaves)   
- [5.5 Estruturas de Controle (if, switch)](#5.5-Estruturas-de-Controle)   
- [5.6 Estruturas de Repetição (while, for, do-while)](#5.6-Estruturas-de-Repetição)   
- [5.7 Variáveis e Atributos](#5.7-Variáveis-e-Atributos)   
- [5.8 Structs e Enums](#5.8-Structs-e-Enums)    
----

## 5. Formatação
## 5.1 Indentação
	
Para indentação será usado o padrão de tabulação de 4 espaços.
``` C++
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
                          img->GetRotationAngle(), img->GetSDLPivot(),
                          img->GetSDLFlip());

if (result < 0) {
    ERROR(SDL_GetError());
}
```

- Quebrar antes de operadores;

``` c++
if(((posR1.m_x <= (posR2.m_x + r2->GetWidth()))   
     && ((posR1.m_x + r1->GetWidth())>=posR2.m_x))  
     && ((posR1.m_y <=(posR2.m_y + r2->GetHeight())) 
     && ((posR1.m_y + r1->GetHeight())>=posR2.m_y)) 
     && (r1->m_owner->active) && (r2->m_owner->active)) {
    collision=true;
}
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
