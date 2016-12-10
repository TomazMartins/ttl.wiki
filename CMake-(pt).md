# O CMake
**CMake** é um sistema multiplataforma, de licença livre, que permite o gerenciamento de processos de construção (_build_) de softwares escritos em C++. Para isso, utiliza-se de geração automatizada de arquivos de geração padrão nativos do sistema em uso. A partir de arquivos de configuração próprios, chamados de **CMakeLists.txt**, pode-se solicitar ao que o CMake crie arquivos de geração com o intuito de compilar código-fonte, criar bibliotecas (estáticas ou dinâmicas), empacotadores e executáveis ([KITWARE][kitware], 2016).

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

# Referências Bibliográficas
KITWARE. **CMake**. Disponível em: <https://cmake.org/>. Acesso em: 09 de Dezembro de 2016.

TUAN, Nguyen Anh. **Learning CMake: A beginner's guide**. Disponível em: <https://tuannguyen68.gitbooks.io/learning-cmake-a-beginner-s-guide/content/index.html>. Acesso em: 10 de Dezembro de 2016.

[kitware]: https://cmake.org/
[tuan]: https://tuannguyen68.gitbooks.io/learning-cmake-a-beginner-s-guide/content/index.html