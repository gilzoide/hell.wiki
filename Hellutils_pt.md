Cinto de utilidades do _hell_

COMO ACESSAR
------------
Todas as funções úteis providas por _hell_ estão no arquivo __utils.lua__, bem documentadas (talvez até mais atualizadas que esta página de wiki). Elas estão todas disponíveis na _table_ global `utils`, também disponível em `hell.utils`.

Use e abuse, crie novas, reclame se precisar ;-)


O QUE FAZEM
-----------
Cada função, como usar e o que fazem.

- __changeExtension__
  + Troca a extensão de `arquivo` para `extensão`
  + parâmetros:
    * extensão: String com nova extensão. Retira extensão se vazia `''`
    * arquivo: String com nome do arquivo. Se esse ainda não possui extensão, ela é adicionada
  + retorno: `arquivo` com a `extensão` nova
- __cloneTable__
  + Cria uma _table_ igual à passada como parâmetro, cópia rasa (_shallow copy_)
  + parâmetros:
    * src: _table_ original
  + retorno: cópia de `src`
- __concat__
  + Concatena todos valores do argumento separados por `sep`, se for uma _table_, ou o próprio valor inalterado
  + parâmetros:
    * t: a _table_ a ter seus valores juntados, ou um valor qualquer inalterado
    * sep: separador a ser usado. Padrão: espaço em branco `' '`
  + retorno: resultado da concatenação
- __curry__
  + Aplica parcialmente os argumentos extras à função dada. É uma técnica de programação funcional
  + parâmetros:
    * func: função a ter argumentos aplicados
    * ... : argumentos variados a serem ligados à função `func`
  + retorno: uma nova função que, quando chamada, chama `func` com os primeiros argumentos dados fixados
- __fmap__
  + Mapeia a função `f` ao valor `t` ou aos campos da _table_ `t`. A função é aplicada somente aos campos numéricos da _table_, como esse fosse um vetor. Também é uma técnica de programação funcional
  + parâmetros:
    * f: função a ser aplicada a `t`
    * t: um valor único alvo da aplicação de `f`, ou uma _table_ com campos alvo. Se `forçar_table` estiver ativo, se `t` for um valor único, esse será encapsulado em uma _table_
    * forçar_table: booleano sinalizando se quer forçar que saída seja uma _table_ ou não. Padrão: `false`
  + retorno: se `t` não for _table_, retorno de `f` aplicado a `t` ou esse encapsulado em uma _table_ se `forçar_table` for `true`, senão uma nova _table_ contendo os resultados de `f` aplicados a cada campo numérico de `t`
- __getNestedField__
  + Busca o campo `campo` recursivamente dentro da _table_ `t`, procurando em _tables_ internas a cada caracter `.` encontrado
  + parâmetros:
    * campo: campo a ser pesquisado, podendo conter `.`s para campos dentro de _tables_ internas
    * t: _table_ origem, onde será buscado `campo`
  + retorno: valor do campo, ou `nil` caso `campo` não encontrado
- __getOption__
  + Retorna o valor da opção de linha de comando `opt`. Lembre que se a opção não existir no _hell_, retorno será sempre `nil`
  + parâmetros:
    * opt: nome da opção de linha de comando desejada
  + retorno: valor da opção
- __getRootPath__
  + retorno: caminho do script raiz
- __getVersion__
  + retorno: _string_ com versão atual do programa
- __getcwd__
  + retorno: _string_ contendo caminho absoluto da pasta atual (assim como a função `getcwd` do padrão POSIX)
- __glob__
  + Procura arquivos com padrão `padrão` a partir do diretório atual, usando internamente a função `glob` do padrão POSIX
  + parâmetros:
    * padrão: padrão a ser procurado
  + retorno: table com os arquivos encontrados, que pode estar vazia
- __id__
  + parâmetros:
    * arg: o argumento a ser retornado
  + retorno: o próprio argumento intacto, útil para ser usado com `fmap` para certamente se ter uma _table_ `certamenteUmaTable = utils.fmap (utils.id, t, true)`
- __lazyPrefix__
  + Prefixa uma _string_ qualquer, somente se essa ainda não possuir o prefixo `prefixo` indicado
  + parâmetros:
    * prefixo: prefixo desejado
    * str: _string_ original, a que se quer ter o prefixo `prefixo`
  + retorno: `str` intacta ou prefixada com `prefixo`
- __makePath__
  + Constrói um caminho com vários nomes de diretórios, separando-os por `/` ou `\`, dependendo do sistema operacional
  + parâmetros:
    * ... : diretórios a serem juntados por `hell.os.dir_sep`
  + retorno: _string_ com o caminho formado
- __makeRelative__:
  + Constrói um caminho relativo entre `base` e `caminho`, a partir de suas separações de caminho `/`. O algoritimo:
    * ignora caminhos `./`
    * ignora `base`, se `caminho` já é prefixado por `base`
    * caso seja encontrado um `../`, desempilha um caminho, se possível
  + parâmetros:
    * base: caminho base
    * caminho: caminho a ser processado
  + retorno: caminho relativo entre `base` e `caminho`
- __prefix__
  + Prefixa uma _string_ qualquer com `prefixo`
  + parâmetros:
    * prefixo: prefixo a ser usado
    * str: _string_ alvo
  + retorno: `str` prefixada com `prefixo`
- __recursiveGlob__
  + Executa chamadas `utils.glob` com o `padrão` dado a cada subdiretório encontrado a partir do diretório `base`. __CUIDADO__: essa função não detecta links circulares, o que leva a um loop infinito!
  + parâmetros:
    * padrão: padrão procurado, seguindo as regras da função `glob` do padrão POSIX
    * base: diretório base, a partir de onde será procurado o padrão
  + retorno: table com os arquivos encontrados, que pode estar vazia
- __shell__
  + Executa um `comando` da linha de comando, retornando sua saída padrão (_stdout_)
  + parâmetros:
    * comando: comando a ser executado
    * mostrarErros: booleano sinalizando se mensagens de erros (_stderr_) devem ser levadas em consideração
  + retorno: _string_ com a saída do `comando`, ou `nil` se nenhuma saída foi lida
- __subst__
  + Executa substituição de variáveis em `str` a partir de campos da _table_ `t`, usada na [substituição de variáveis do comando de _Builders_](Builder_pt#comando). Caso o valor de um campo seja `nil`, valor substituído será uma _string_ vazia `''`. É possível escapar o identificador de variáveis `$` usando outro `$` logo após o primeiro
Builder_pt#comando
  + parâmetros:
    * str: _string_ a ter as variáveis substituídas
    * t: _table_ que contém os campos com valores usados na substituição
  + retorno: _string_ com as variáveis substituídas
- __takeDirectory__
  + Extrai o diretório base de `caminho`
  + parâmetros:
    * caminho: caminho a ter o diretório extraído
  + retorno: _string_ contendo o diretório
- __takeFilename__
  + Extrai o nome do arquivo de `caminho`
  + parâmetros:
    * caminho: caminho a ter o nome do arquivo extraído
  + retorno: _string_ contendo o nome do arquivo

---------------------
[Ir pro começo](Home)