## Instalando o compilador

O compilador necessário para compilar o código é o _g++_, segue abaixo a lista de comandos para instalá-lo.

`$ sudo apt-get install gcc`

`$ sudo apt-get install g++`

`$ sudo apt-get update`

Caso ocorra algum problema na instalação do _g++_, dê um `sudo apt-get update` e tente novamente. Se o problema persistir, um `sudo apt-get upgrade` deve resolver.

## IDE

Foi definido que será utilizada uma _IDE_ e ela será o _CodeBlocks_, você pode instalar ele pela central de programas do _Ubuntu_ ou se preferir rode os seguintes comandos no terminal.

`$ sudo add-apt-repository ppa:damien-moore/codeblocks-stable`

`$ sudo apt-get update`

`$ sudo apt-get install codeblocks`

## Habilitando todos os warnings

Com o foco em técnicas de programação, é altamente recomendado que se compile com todos os _warnings_ ligados, o comando para tal tarefa é:

`$ gcc -Wall -Wextra -Werror -Wpedantic main.c -o main`


## Ferramenta de análise estática

Também utilizaremos uma [ferramenta de análise estática](https://github.com/andrebargas/2018.2-TecProg-Deadly-Wish/wiki/Ferramenta-de-an%C3%A1lise-est%C3%A1tica) que é o _Cppcheck_. Após compilar o código e antes de executá-lo, rode a ferramenta com o seguinte comando:

`$ cppcheck --enable=all main.c` 

***
*PS.:* Falta concluir este tutorial com a integração do _codeblocks_ com os novos comandos para a compilação e uso da ferramenta de análise estática.
