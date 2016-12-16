# O CMake
**CMake** é um sistema multiplataforma, de licença livre, que permite o gerenciamento de processos de construção (_build_) de softwares escritos em C++. Para isso, utiliza-se de geração automatizada de arquivos de geração padrão nativos do sistema em uso. A partir de arquivos de configuração próprios, chamados de **CMakeLists.txt**, pode-se solicitar ao CMake crie arquivos de geração com o intuito de compilar código-fonte, criar bibliotecas (estáticas ou dinâmicas), empacotadores e executáveis ([KITWARE][kitware], 2016).

CMake suporta a criação de projetos com complexa hierarquia de diretórios e dependência de diversas bibliotecas. É possível também o suporte de projetos em que o executável final é construído apenas quando diversos executáveis intermediários são construídos em uma ordem específica ([KITWARE][kitware], 2016).

# Construindo Sistemas
Nesta seção serão explorados os meios de uso do CMake. Isto estará concentrado em diversas subseções, nas quais falar-se-á sobre _scripts_ simples, os comandos e explicação sobre os comandos mais comuns e modo de usá-los, o CMake e as opções de linha de comando, dentre outros.

## O Básico
Para uma demonstração básica do CMake cabe o uso de exemplos, e nada melhor do que o famoso **Hello World**. Consta abaixo o código:

```cpp
#include <iostream>


using namespace std;


int main( int argc, char** argv )
{
    cout << "Hello World" << endl;
    return 0;
}
```

Tendo código em C++ escrito acima, agora podemos criar o nosso **CMakeLists.txt**. Ele ficará assim:

```cmake
# Specify the minimum version for CMake
#
cmake_minimum_required( VERSION 2.8 )

# Project's Name
#
project( Hello )

# Set the output folder where your program will be created
#
set( CMAKE_BINARY_DIR ${CMAKE_SOURCE_DIR}/bin )
set( EXECUTABLE_OUTPUT_PATH ${PROJECT_BINARY_DIR}/bin )
set( LIBRARY_OUTPUT_PATH ${PROJECT_BINARY_DIR}/lib )

# The following folder will be included
#
include_directories( "${PROJECT_SOURCE_DIR}" )

# Create a executable
#
add_executable( test ${PROJECT_SOURCE_DIR}/hello.cpp )
```

Agora, explicando linha por linha:

A primeira linha utiliza-se do comando `cmake_minimum_required( )`, que serve para indicar a versão mínima do CMake a ser utilizada para que o _script_ funcione corretamente.

A terceira linha, `project( Hello )`, utiliza o comando `project( )` que serve para indicar o nome que o projeto irá receber. No caso, _Hello_.

As linhas

```cmake
set( CMAKE_BINARY_DIR ${CMAKE_SOURCE_DIR}/bin )
set( EXECUTABLE_OUTPUT_PATH ${PROJECT_BINARY_DIR}/bin )
set( LIBRARY_OUTPUT_PATH ${PROJECT_BINARY_DIR}/lib )
```

Utilizam-se do comando `set( )`, que serve para declarar uma variável e atribuir um valor a ela. A variável `CMAKE_BINARY_DIR`, `CMAKE_SOURCE_DIR` e `PROJECT_BINARY_DIR` já são variáveis do CMake. Cada uma representa um determinado dado, apresentaos a seguir:

* `CMAKE_BINARY_DIR`: indica o raíz da árvore de diretórios relativos aos binários do projeto. Por padrão, coincide com o diretório apontado por `CMAKE_SOURCE_DIR`.
* `CMAKE_SOURCE_DIR`: indica a raíz da árvore de diretórios do projeto do CMake.
* `PROJECT_BINARY_DIR`: contém o caminho completo para a raíz da árvore de binários do projeto.
* `PROJECT_SOURCE_DIR`: contém o caminho completo para a raíz do projeto.

As variáveis `EXECUTABLE_OUTPUT_PATH` e `LIBRARY_OUTPUT_PATH` foram declaradas agora e atribuído à elas um caminho indicando o local dos binários (executáveis) e das bibliotecas, respectivamente.

A linha 17 contém o comando `include_directories( )` inclui um diretório ao projeto.

A linha 21 contém o comando `add_executable( )` adiciona um executável, a partir do(s) código(s) fonte(s) indicado(s) no comando.

Para finalizar, basta agora solicitar a construção do projeto pelo CMake, utilizando-se das linhas de comando:

```bash
$ cmake -H. -Bbuild
$ cmake --build build -- -j3
```

## Principais Comandos

### ```add_executable( )```

**Definição**
```
Adiciona um executável ao projeto, a partir do arquivo fonte especificado.
```

**Sintaxe**
```cmake
add_executable( <name> [WIN32] [MACOSX_BUNDLE] [EXCLUDE_FROM_ALL] source_1 [source_2...] )
```

O termo ```<name>``` é o nome que o objeto executável terá, construído a partir do arquivo fonte mencionado na chamada do comando (```source_1```). É importante ressaltar que o ```<name>``` deve ser **único**. O local em que o objeto ```<name>``` será construído é, por padrão, o diretório raíz. Para alterar isso deve-se reconfigurar a variável ```CMAKE_RUNTIME_OUTPUT_DIRECTORY```. Para isso, usa-se o comando ```set( )```.

As opções ```WIN32```, ```MACOSX_BUNDLE``` e ```EXCLUDE_FROM_ALL```, quando usadas, acionam essas propriedades. Para maiores detalhes, deve-se verificar a documentação.

### ```add_library( )```

**Definição**
```
Adiciona uma biblioteca ao projeto usando o arquivo fonte especificado.
```

**Sintaxe**
```cmake
add_library( <name> [STATIC | SHARED | MODULE] [EXCLUDE_FROM_ALL] source_1 [source_2...] )
```

O termo ```<name>``` é o nome que o objeto executável ter0á, construído a partir do arquivo fonte mencionado na chamada do comando (```source_1```). É importante ressaltar que o ```<name>``` deve ser **único**. O nome que a biblioteca receberá dependerá da plataforma em que se estar desenvolvimento, pois o nome é gerado conforme a plataforma nativa (```lib<name>.a``` ou ```<name>.lib```).

As principais opções na sintaxe de adição de bibliotecas seguem abaixo:

* ```STATIC```: coleção de arquivos de objetos que são _linkados_ (vinculados) a outro destino quando usados.
* ```SHARED```: coleção de arquivos de objetos que são _linkados_ dinamicamente e carregados em tempo de execução.
* ```MODULE```: _plugins_ não _linkados_ a outros destinos, mas que podem ser carregados dinamicamente em tempo de execução.

# Referências Bibliográficas
KITWARE. **CMake**. Disponível em: <https://cmake.org/>. Acesso em: 09 de Dezembro de 2016.

TUAN, Nguyen Anh. **Learning CMake: A beginner's guide**. Disponível em: <https://tuannguyen68.gitbooks.io/learning-cmake-a-beginner-s-guide/content/index.html>. Acesso em: 10 de Dezembro de 2016.

[kitware]: https://cmake.org/
[tuan]: https://tuannguyen68.gitbooks.io/learning-cmake-a-beginner-s-guide/content/index.html