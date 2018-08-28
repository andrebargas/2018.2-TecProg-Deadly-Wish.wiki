# Cppcheck

O _Cppcheck_ é uma ferramenta de análise estática de código para aplicações escritas em C/C++, o objetivo principal da ferramenta é encontrar erros que normalmente não são identificados pelo compilador, incluindo:
* Desreferenciamento de um ponteiro não inicializado.
* Acesso fora dos limites de um vetor.
* Utilização de variáveis não inicializadas.
* Vazamento de recursos (arquivos abertos mas não fechados, memória alocada mas não desalocada, etc).
* Avisos sobre código não utilizado ou duplicado.
É um projeto de código-aberto, no momento hospedado no _Sourceforge_, com suporte aos sistemas operacionais _GNU/Linux_, _Windows_ e _Mac_.

## Instalação

Você pode instalá-lo no seu _Ubuntu_ com o comando:

`$ sudo apt-get install cppcheck`

## Rodando a ferramenta

Para rodar o _Cppcheck_ no seu código digite:

`$ cppcheck main.c`

O parâmetro `enable=all` permite realizar todas as checagens existentes:

`$ cppcheck --enable=all test.c`

## Estendendo o Cppcheck

O _Cppcheck_ pode ser estendido criando-se novas regras de checagem com [expressões regulares](http://cppcheck.sourceforge.net/manual.html#idp5636912) ou mesmo através de [módulos escritos em _Python_](http://cppcheck.sourceforge.net/manual.html#idp5667152).

## Bônus

À propósito, o parâmetro `doc` permite exibir todas as checagens que podem ser realizadas pelo _Cppcheck_:

`$ cppcheck --doc`

E você pode conferir o [manual](http://cppcheck.sourceforge.net/manual.pdf), usando o comando:

`$ man cppcheck`