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
-- construindo um programa em linguagem C. Usa o _Builder_ 'c'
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

Note que o único jeito de substituir uma _string_ começada com '&' pela original é começá-la com '!&'.


USANDO VARIÁVEIS DA LINHA DE COMANDO
------------------------------------
Assim como descrito no [design do comando hell](Bin Design_pt), pode-se definir variáveis através da chamada ao comando `hell`. Lembre-se que se a variável não for definida pela linha de comando, ela tem o valor `nil`. Valores padrão para a variável podem ser definidas usando `or` no Lua:
```lua
prefix = prefix or "/usr/local"
```

CAMPOS PADRÃO
-------------
Há campos padrão, que qualquer _build_ pode ter, e que não dependem do _Builder_. São eles:
- outDir: diretório (pasta) de saída (para diretório de saída para todas as _builds_, use o campo `hell.outDir`)
- keepDirStructure: mantém a exata estrutura do diretório atual em relação ao script da raiz, por exemplo
```lua
-- estando na pasta "src/"
build {

}
```
- multinput: roda uma _build_ para cada um dos arquivos de entrada especificados, ao invés de rodar uma _build_ só com todos os arquivos de entrada

---------------------
[Ir pro começo](Home)