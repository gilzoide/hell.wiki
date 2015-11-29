Construindo novos _Builders_

O QUE SÃO
---------
_Builders_ são regras para construir os mais diversos tipos de arquivos de entrada. Metade do porquê _hell_ foi criado é o uso de _Builders_ diretamente na função [_build_](Hell-scripts_pt#a-funÇÃo-build). Para isso, _Builders_ são simples e dinâmicos, os tornando flexíveis e facilmente extensíveis.


CRIANDO BUILDERS
----------------
Para criar um _Builder_ funcional, aceito por _build_, basta usar a função __Builder__, que aceita uma _table_ como argumento, com os campos a serem copiados.

```lua
copy = Builder {}
```


COMANDO
-------
Todo _Builder_ deve conter um comando a ser executado. Tendo isso em mente, o campo `builder.cmd` deve conter uma _string_, correspondente a seu comando. Comandos vazios `''` não são executados (é assim que _hell_ faz para executar _exclusiveTargets_ somente quando sua _target_ é chamada).

Sendo uma regra de construção, _Builders_ possuem em seus comandos variáveis a serem substituídas. Variáveis são identificadas por `$`. Ao chamar a função _build_, _hell_ executa a substituição de variáveis no comando por campos do _Builder_. Por exemplo:

```lua
-- comando `cp` recebe um `input' e `output'
copy = Builder {
    cmd = 'cp $input $output'
}
-- ao chamar `build`, hell substitui '$input' por 'arquivo' e '$output' por 'saida'
build {
    input = 'arquivo',
    output = 'saida',
    builder = copy
}
-- comando chamado será: "cp arquivo saida"
```

Se um campo a ser substituído for uma _table_, seus valores são concatenados por espaços:

```lua
-- comando `cp` recebe um `input' e `output'
copy = Builder {
    cmd = 'cp $input $output'
}
-- ao chamar `build`, hell substitui '$input' por 'arquivo' e '$output' por 'saida'
build {
    input = {'arquivo1', 'arquivo2'},
    output = 'pastaDestino',
    builder = copy
}
-- comando chamado será: "cp arquivo1 arquivo2 pastaDestino"
```


PREPARAÇÃO DE CAMPOS
--------------------
Muitas das vezes, campos devem ser preparados antes de poderem ser substituídos no comando. Pensando nisso, _hell_ permite que _Builders_ tenham funções de preparação por campo, que são chamadas dentro da função _build_ antes do comando ser substituído.

Fuções de preparação são campos do _Builder_ e devem chamar `prepare_<ponha aqui o nome do seu campo>`. Elas recebem como argumento o valor do campo original, e o nome do arquivo de entrada (campo _input_). Lembre-se que se o campo não existir, o valor do argumento será _nil_.

```lua
-- se não especificar o nome da saída, é usado o nome da entrada
copy = Builder {
    cmd = 'cp $input $output',
    prepare_output = function (output, input)
        return output or 'copia_de_' .. input
    end
}
-- comando chamado será: "cp arquivo.txt copia_de_arquivo.txt"
build {
    input = 'arquivo.txt',
    builder = copy
}
```

Como o campo _input_ é usado como argumento das funções de preparação, sua preparação é executada antes de todas as outras. Além disso, para possibilitar [_pipeBuilds_](Builder_pt#pipe-builds), a função `prepare_input` recebe como argumentos o campo _input_ e o próprio _Builder_.


PIPE BUILDS
-----------
Algumas construções podem depender de outras intermediárias, que não adiantam existir por si só. Para isso, pode se fazer um _pipe_, de modo que uma _Build_ seja executada antes de outra, produzindo a saída intermediária necessária. Isso é útil, por exemplo, para compilarmos programas em C usando arquivos objeto, que são _pipeBuilds_ da construção de um executável.


EXTENDENDO BUILDERS
-------------------
_Builders_ podem ser extendidos usando o método `extend`. Assim, campos do _Builder_ são extendidos com campos da _table_ passada como argumento (gentilmente chamada, nessa explicação, de _T_). As regras seguidas são as seguintes:

- Se _Builder_ tem um campo e _T_ não, o campo original é mantido
- Se _T_ tem um campo e _Builder_ não, o novo campo é adicionado
- Se ambos _Builder_ e _T_ têm um campo de mesmo nome e ambos são de tipos diferentes, o novo campo substitui o original
- Se ambos _Builder_ e _T_ têm um campo de mesmo nome, ambos são do tipo _string_
    + e o campo de _T_ começa com o caractere '!', o novo campo substitui o original (perdendo o '!')
    + e o campo de _T_ começa com o caractere '&', o novo campo é concatenado ao original (perdendo o '&'), separados por um espaço em branco
    + e o campo de _T_ não começa com os caracteres '!' nem '&', o novo campo substitui o original

Note que o único jeito de substituir uma _string_ por outra começada com '&' é começá-la com '!&'.

Ao atribuir um novo _Builder_ a um campo de um _Builder_, o novo _Builder_ é extendido do original. Isso é feito como modo de modularização, quando há _Builders_ parecidos.


AJUDA
-----
Todos nós precisamos de ajuda às vezes, principalmente quando estamos programando (escrever _scripts_ de construção também é programar =D). Pensando nisso, _hell_ oferece ajuda para _Builders_. Você como um bom programador, se preocupa com o usuário, querendo sempre ajudá-lo, então basta escrever uma _string_ no campo `help` do seu _Builder_, e voilà! Ao chamar `hell -hb nomeDoSeuBuilder`, _hell_ escreverá as informações dadas (se houver), e por fim a _string_ de comando `builder.cmd`, bem útil na maioria dos casos.

```lua
copy = Builder {
    cmd = 'cp $input $output',
    help = [[
Copia um arquivo 'input' para 'output'
Caso 'output' não seja especificado, usa "'copia_de_' + input" como saída]],
    prepare_output = function (output, input)
        return output or 'copia_de_' .. input
    end
}
--[[ Ao chamar `hell -hb copy`, a saída será:

hell: reading build script(s)
hell: all set, let's see what we got

hell: !!! help:
"myCopy" Builder
Copia um arquivo 'input' para 'output'
Caso 'output' não seja especificado, usa "'copia_de_' + input" como saída
cmd: cp $input $output

Use `hell -H` for more help.
--]]
```


---------------------
[Ir pro começo](Home)