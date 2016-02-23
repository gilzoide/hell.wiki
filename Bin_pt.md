Como usar o comando _hell_


USO
---
`hell [OPÇÕES...] [TARGET] { build | clean | install | uninstall } [var=valor]`


OPÇÕES
------
```
-f ARQUIVO|--file=ARQUIVO -> especifica o arquivo a ser usado como script

-j N|--jobs=N            -> especifica o número de 'jobs' a serem executados em paralelo

-s|--silent              -> não escreve na stdout

-v|--verbose             -> mais informações: mostra todos os comandos rodados, ignorando o campo 'echo'

-l|--list-targets        -> lista quais as targets que existem no script

-V|--version             -> mostra versão do software. Deve ficar em '0.1.0' por bastante tempo xP

-h|--help                -> mostra ajuda, padrão ou não (assim como no scons, você pode sobrescrever mensagem de ajuda)

-H|--help-options        -> mostra ajuda padrão de opções do hell

-hb BUILDER|--help-builder=BUILDER -> mostra ajuda do Builder

-n|--no-exec            -> não executa os comandos especificados, só os mostra

-F|--force              -> força que todas as builds sejam executadas

-t|--timer              -> mostra tempo de execução da build

-d|--dependency-tree    -> mostra árvore de dependências pra target especificada (ainda não implementado)

-c|--clean-outdir       -> ao executar `hell clean`, remover simplesmente a pasta hell.outdir (se essa existir)

-g, --debug             -> imprime toda a pilha de chamada quando asserção falhar

-C|--ignore-cyclic-dependencies	-> assina um contrato que diz "estou
ciente de que existem dependências cíclicas e não responsabilizo o criador do
hell se meu pc pegar fogo"

--                      -> para de ler opções de linha de comando, deixando o resto na variável global `arg'
```


COMANDOS
--------
Ao chamar o _hell_ sem as opções -VhH, ele espera um comando a ser executado. Os comandos
esperados são um desses: __build__, __clean__, __install__, __uninstall__. Se nenhum comando
for especificado, o padrão usado é _build_.

- build: executa as chamadas de _build_
- clean: limpa todas as saídas das chamadas de _build_
- install: executa as chamadas de _install_
- uninstall: limpa todas as saídas das chamadas de _install_


TARGETS
-------
Ao chamar o _hell_ sem -VhH, ele pode receber uma _Target_ a ser construída.
A _Target_ nada mais é que uma table do Lua que contém as builds a serem executadas, especificadas pela função [target](Hell-scripts_pt#targets).

Se nenhuma _target_ é especificada, _hell_ constrói todas as builds que encontrar.

Exemplos: `hell yeah clean`, `hell yeah_man`, `hell is_on_fire install`


VARIÁVEIS
---------
Ao chamar o comando `hell`, pode-se especificar definições de variáveis. A sintaxe é `var=valor`, que define que a variável "var" receberá o valor "valor".

__Importante:__
- valores definidos assim serão strings, mesmo "1", ou "true"
- tais variáveis são [variáveis de ambiente](http://www.lua.org/manual/5.2/pt/manual.html#2.2), ou seja, tais valores modificados dentro de scripts recursivos chamados usando a flag _scope_ são perdidos na volta

Exemplo: `hell build debug=1`, `hell install prefix=/usr/local`


OPÇÕES DE LINHA DE COMANDO
--------------------------
No Lua, opções de linha de comando estão disponíveis na variável global `arg`. Ao ler opções de linha de comando, _hell_ exclui as opções dadas de `arg`, até que encontre a opção `--`. Quando isso acontece, _hell_ para de ler as opções, e tudo o que sobrar estará na variável global `arg`, pronto para ser usada normalmente.


SCRIPTS
-------
Por padrão, _hell_ procura por arquivos de script _hell_: 'hellfire' e 'hellbuild', nessa ordem.

Porém qualquer nome de script pode ser especificado usando a opção -f|--file.

---------------------
[Ir pro começo](Home)