Como escrever scripts _hell_


NOMES
-----
Por padrão, os nomes de scripts _hell_ são "hellfire" e "hellbuild", mas qualquer nome pode ser usado (inclusive "script sem nome.sem_extensão", porém isso não é encorajado).


LUA
---
Scripts _hell_ nada mais são que scripts [Lua](http://www.lua.org/portugues.html). Assim, qualquer linha em Lua é válida!


A FUNÇÃO BUILD
--------------
A função mais importante do _hell_, de onde gira metade do porquê o programa foi criado, é a função __build__ (verbo "construir"). Essa função especifica uma construção (chamada _build_, agora como substantivo) a ser processada.

A função _build_ espera um argumento: uma table do Lua com os campos necessários.
A table deve conter, no mínimo, um _input_ (arquivo de entrada).
Como a função espera só uma table como argumento, pode-se usar a facilidade do Lua de chamar a função sem usar os parênteses.

Exemplo:
```lua
build {
    input = "oi.sou_uma_entrada"
}
```

A função _build_ usa [Builders](Builder_pt) para construir as entradas, que são fórmulas para construir os mais diversos tipos de coisas! A função _build_ deduz o _Builder_ a partir da extensão do arquivo (usando um _Builder_ de mesmo nome). Por exemplo:
```lua
-- construindo um programa em linguagem C. Usa o Builder 'c'
build {
    input = "oi_mundão.c"
}
```

Se o programa não conseguir deduzir o _Builder_ a ser usado, o padrão 'copy' é usado, somente copiando os arquivos de entrada.

Pode-se especificar o _Builder_ a ser utilizado no campo 'builder' da table, ou então chamar a função _build_ implicitamente a partir do _Builder_:
```lua
-- usando o campo 'builder'. Nesse caso, vai somente copiar o arquivo
build {
    input = "outro.c",
    builder = copy
}

-- agora usando o Builder. Faz exatamente a mesma coisa que o exemplo acima
copy {
    input = "outro.c"
}
```

CAMPOS
------
O _hell_, ao executar uma chamada _build_, internamente extende o _Builder_ com os campos fornecidos na table (gentilmente chamada, nessa explicação, de _T_) passada como argumento para a função. As regras seguidas são as seguintes:

- Se _Builder_ tem um campo e _T_ não, o campo original é mantido
- Se _T_ tem um campo e _Builder_ não, o novo campo é adicionado
- Se ambos _Builder_ e _T_ têm um campo de mesmo nome e ambos são de tipos diferentes, o novo campo substitui o original
- Se ambos _Builder_ e _T_ têm um campo de mesmo nome, ambos são do tipo _string_
    + e o campo de _T_ começa com o caractere '!', o novo campo substitui o original (perdendo o '!')
    + e o campo de _T_ começa com o caractere '&', o novo campo é concatenado ao original (perdendo o '&'), separados por um espaço em branco
    + e o campo de _T_ não começa com os caracteres '!' nem '&', o novo campo substitui o original

Note que o único jeito de substituir uma _string_ por outra começada com '&' é começá-la com '!&'.


USANDO VARIÁVEIS DA LINHA DE COMANDO
------------------------------------
Assim como descrito em [chamando o comando hell](Bin_pt#variÁveis), pode-se definir variáveis através da chamada ao comando `hell`. Lembre-se que se a variável não for definida pela linha de comando, ela tem o valor `nil`. Valores padrão para a variável podem ser definidas usando `or` no Lua:
```lua
prefix = prefix or "/usr/local"
```
Lembre-se também que qualquer variável definida pela linha de comando será do tipo _string_.


A TABLE HELL
------------
Existe uma table do Lua especial definida, a table __hell__. Ela contém os seguintes campos:
- __outdir:__ caminho base para saídas. Se especificada, toda saída recebe como prefixo o diretório _outdir_
- __help:__ _string_ de ajuda específico do script. É mostrado quando chamado o programa com a flag -h|--help
- __os:__ table com informações sobre o sistema operacional:
    + __name:__ nome do sistema operacional.
    + __arch:__ nome da arquitetura do processador ('x86', 'x86_64', 'ia64', 'ppc', 'arm', 'arm64', 'mips' ou 'unknown')
    + __prefix:__ diretório base padrão para instalação
    + __exe_ext:__ extensão de arquivos executáveis
    + __obj_ext:__ extensão de arquivos objeto
    + __shared_ext:__ extensão de bibliotecas compartilhadas
    + __dir_sep:__ caractere separador de diretório
- __utils:__ table com várias funções que podem ser úteis. Ver [hellutils](Hellutils_pt).


CAMPOS PADRÃO
-------------
Há campos padrão, que qualquer _build_ pode ter, e que não dependem do _Builder_. São eles:
- __outdir:__ diretório de saída. Sobrepõe o _hell.outdir_
- __keepDirStructure:__ mantém a exata estrutura do diretório atual em relação ao script da raiz, por exemplo:
```lua
-- define a pasta base de saída, que é criada se não existir
hell.outdir = "build"
-- estando no script "src/hellfire", essa build
-- copiará o arquivo "teste" para a pasta "build/src"
build {
    input = "teste",
    keepDirStructure = true
}
```
- __multinput:__ roda uma _build_ para cada um dos arquivos de entrada especificados, ao invés de rodar uma _build_ só com todos os arquivos de entrada
```lua
build {
    input = {'um', 'dois', 'tres'},
    multinput = true
}
-- é exatamente a mesma coisa que
for _, arquivo in ipairs {'um', 'dois', 'tres'} do
    build {
        input = arquivo
    }
end
```
- __echo:__ diz o que será escrito ao executar _build_. Se esse campo não existir, será escrito o próprio comando executado. É ignorado se chamar o programa com a flag -v|--verbose.


CHAMANDO SCRIPTS HELL
---------------------
Dentro de um script _hell_, pode-se chamar outro script _hell_. Para isso, use a função `addHellBuild`, ou seu apelido `feedHellFire`. Essa função recebe o nome do próximo script, executa-o, e retorna o valor de retorno do script, se existir. É útil ao se ter no projeto uma organização em várias pastas. Exemplo:

__hellfire__
```lua
-- Árvore do projeto:
-- \- hellfire
-- |- src/
-- |  \- oi.c
-- |  |- gente.c
-- |  |- hellfire
-- |
-- |- include/
-- |  \- foo.h
-- |  |- debug.h
-- |
-- |- luascripts
--    \- config.lua
--    |- hellfire
hell.outdir = 'build'
feedHellFire ("src/hellfire")
feedHellFire ("luascripts/hellfire")
```
__src/hellfire__
```lua
build {
    input = {'oi.c', 'gente.c'},
    includes = '../include' -- Builder 'c' usa includes: flag '-I../include'
}
```
__luascripts/hellfire__
```lua
build {
    input = 'config.lua'
}
```

TARGETS
-------
__Targets__ (__alvos__) servem para quando se quer espeficar quais _builds_ devem ser executadas ao chamar _hell_. Para isso, basta usar a função __target__:

```lua
-- executável, escrito em C
exe = build {
    input = 'main.c'
}
-- biblioteca, também escrita em C
c.shared {
    input = 'lib.c'
}
-- cria a target "executavel", que constrói somente o executável
target ('executavel', exe)
```

Assim, ao chamar `hell executavel`, somente a _build_ do executável será chamada:

```
$ hell executavel
hell: reading build script(s)
hell: all set, let's see what we got

gcc -o target/main.o target/main.c  -Wall -c   
gcc -o target/main target/main.o  -Wall 
```

É possível também listar as _targets_ existentes usando `hell -l`:

```
$ hell -l
hell: reading build script(s)
hell: all set, let's see what we got

hell: Listing available targets:
executavel
```

Por padrão, todas _builds_ são executadas quando nenhuma _target_ é especificada. Se quiser que uma _target_ seja executada só quando explicitamente chamada, use a função __exclusiveTarget__.


A FUNÇÃO INSTALL
----------------
Muitas das vezes, se quer instalar o produto construído por um _build system_. Para isso, _hell_ possui uma função especializada: a função __install__. Essa função recebe uma [_build_](Hell scripts_pt#a-funÇÃo-build) a ter seu produto instalado, o diretório de destino da instalação, e, opcionalmente, as opções de permissão (só faz sentido em sistemas Unix, são completamente ignoradas no Windows).

```lua
-- constrói o programa "oiMundao" a partir do arquivo fonte
meuOiMundao = build {
    input = 'oiMundao.c'
}
-- instala o programa "oiMundao", resultado da build acima, na
-- pasta "/usr/bin", com permissão '755' (que, aliás, é o valor padrão)
install (meuOiMundao, '/usr/bin', '755')
```

Para permitir que o usuário instale o produto onde bem decidir, o diretório de destino é prefixado com o valor da variável global `prefix`, se ela existir e se o valor dado já não o possuir. Para escolher facilmente o diretório base para instalação, basta chamar o comando _hell_ utilizando a [atribuição de variáveis](Bin_pt#variÁveis).

```lua
-- constrói o programa "oiMundinho" a partir do arquivo fonte
meuOiMundinho = build {
    input = 'oiMundinho.c'
}
-- instala o programa "oiMundinho", resultado da build acima, na
-- pasta "prefix/bin", com permissão '755' (que é o valor padrão)
install (meuOiMundinho, 'bin')
-- se chamarmos o hell especificando o prefixo: `hell prefix=/usr/local`,
-- o programa será instalado no diretório "/usr/local/bin"
-- 
-- caso contrário, `prefix' usado é o valor padrão:
--   - "/usr" em sistemas Unix
--   - %APPDATA% no Windows (será mudado)
```

Se várias _Builds_ hão de ser instaladas no mesmo diretório, pode se passar uma _table_ contendo todas elas para a função _install_.

```lua
-- constrói os arquivos .c
foo = build {
    input = 'foo.c'
}
bar = build {
    input = 'bar.c'
}
baz = build {
    input = 'baz.c'
}
-- e instala todos na mesma pasta (nesse caso, $prefix/bin)
install ({foo, bar, baz}, 'bin')
```


---------------------
[Ir pro começo](Home)