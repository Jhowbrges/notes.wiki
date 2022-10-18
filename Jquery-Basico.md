JQUERY - MEU PRIMEIRO SCRIPT
--------
A syntax do jquery é bem simples. 
após o **$** vem entre os parenteses a parte do documento que está sendo referido a alteração.

EXEMPLO:
----
       $(document).ready(function () {
       / / insira seu código aqui
       } );

Desta forma, todas as funções e parâmetros que vierem depois de *document*, afetarão todo o arquivo.
____
EXEMPLO:
----
           $('h1').ready(function () {
            / / insira seu código aqui
           } );

Os parâmetros serão aplicados somente nas tags h1 do documento.
Isso também pode ser aplicado nas classes e id's do CSS.

A função `.ready` informa ao navegador que os commandos devem ser executados, quando o documento estiver pronto (navegável).  Adicionamos o parentese após o .ready para informar ao navegador que os comandos enlaçados pelos parênteses deverão ser executados no momento em que o documento for navegável.
_______

Agora vamos ver como escrevemos o famoso "Olá mundo!" usando jquery.
EXEMPLO:
-------------

          $(document).ready(function() {
                  alert(“olá mundo!”);
          } );

Em resumo, neste comando, estamos informando ao navegador que, assim que o documento estiver pronto, ele deve escrever na tela “olá mundo”. E esse texto será exibido em uma janela de alerta.
____
Vamos ver esse mesmo comando, mas com um passo amais.
EXEMPLO:
------------

     $(document).ready(function() { 
          $(“a”).click(function() {
                    alert(“olá mundo!”);
           } );
     } );

**Como já foi passado o uso do cifrão `$` informa que elemento será alterado. Nesse caso a tag (“a”).**
______

ADICIONANDO O CSS
----------
Vamos imaginar um código HTML da seguinte forma:
         
  < body>
               < p> < a href= “# ”> clique aqui< / a> < / p>
  < / body>
_____
Como o jquery está se referindo a tag "a", quando a pessoa clicar no **"click aqui"** irá ativar a função que criamos. No caso aparecerá um alerta escrito **"Olá mundo!"**.
_____
Usando alguns comandos em jQuery, é possível alterar a aparência dos documentos, podemos adicionar uma classe que haja em nossos arquivos CSS, ou até mesmo adiciona o CSS de modo inline, ou seja como atributo style da tag.
Para isso, usaremos o comando .addClass.
Temos esse código CSS:
        
    .teste {
      border-width: 3px;
      border-style: dashed;
      border-color: red;
          
 }

E Incluímos esse 
EXEMPLO:
----------           
       $(document).ready(function () {
           $(“a”).click(function() {
                $(“p”).addClass(“teste”);
                 } );
           } );

O que acontecerá? 
Quando clicarmos no **Click aqui** o jquery adicionará o CSS que criamos, que criará uma borda pontilhada em vermelho no link do **Click Aqui**·
_______

Também podemos adicionar uma formatação CSS direto à tag, usando o comando .css(). Dentro dos parênteses, ao invés de .addClass.
Então coloque a formatação desejada.

EXEMPLO:
--------
        $(document).ready(function () {
              $(“a”).click(function() {
                     $(“p”).css(“border”, “3px dashed red”);
               } );
         } );
_____
MODIFICANDO APENAS UMA PARTE DO DOCUMENTO
-----------------
Até o momento sabemos como modificar o documento todo e todas as tags e classes.  Mas há a possibilidade de fazer alterações em campos específicos via jquery.

Para fazer isso, devemos fazer alterações nos ID's.

Supondo que tenhamos esse código CSS:

      .fundo {
            background-color: red;
            color: white;
      }

E tenhamos um HTML:
           < body>
                < p> < a href= “# ”> clique aqui< / a> < / p>
                <ul class="lista" id="lista_teste">Corinthians</ul>
                <ul class="lista" id="lista_teste">Gremio</ul>
            < / body>
 
Então inserimos o seguinte comando via Jquery
EXEMPLO
------------

    $(document).ready(function () {
        $(“# lista_teste”).hover(function() {
             $(this).addClass(“fundo”);
         } , function() {
              $(this).rem oveClass(“fundo”);
        } );
    } );
________
Com esse comando você irá modificar apenas os itens que contenham a ID
“lista_teste”, no momento em que você passar o mouse sobre eles.
Agora, vamos aprofundar o código ainda mais. Ao invés de modificar a lista toda, que tal modificar apenas um único item dessa lista?
Para isso, adicione o código
EXEMPLO
------------

     $(docum ent).ready(function () {
         $(“# lista_teste li: last”).hover(function() {
              $(this).addClass(“fundo”);
         } , function() {
             $(this).rem oveClass(“fundo”);
         } );
     } );
____________

Com isso, apenas o último item da lista irá ser modificado quando você passar o mouse por cima dele, caso o mouse seja passado no resto da lista, nenhuma alteração será feita. Agora vamos entender o que nós escrevemos: Aprendemos um comando novo; o (this), ele faz a referência ao último elemento que foi alterado no script. Nesses casos, o ID “lista_teste”
e o último item desta lista.
_____________
Agora vamos inserir um **Botão** no HTML:

          * < body>
                  < p> < a href= “# ”> clique aqui< / a> < / p>
                  <ul class="lista" id="lista_teste">Corinthians</ul>
                  <ul class="lista" id="lista_teste">Gremio</ul>
                  <buttom id="botao1">imprima</buttom>
           < / body>*

Agora o com o seguinte 
EXEMPLO:
--------------
     $(document).ready(function () {
         $(“# botao1”).click(function() {
              $(“# lista_t este”).addClass(“fundo”);
          } );
     } );
________
Dessa forma, toda vez que o usuário clicar no botão que possua o ID “botao1”, a lista receberá a classe “fundo”.
________

HIDE E SHOW
----------
Com jQuery, é possível criar um pouco mais de dinamismo ao site. Para isso, iremos usar os comandos **.hide** e **.show**. Como os próprios nomes indicam, esses comandos escondem e mostram o conteúdo de uma tag.
É possível determinar a velocidade com que o conteúdo será escondido / exibido; basta adicionar o parâmetro “fast” para rápido ou “slow” para devagar. É aconselhado o uso desses comandos junto à botões ou links.
 EXEMPLO:
----------
      $(docum ent).ready(function () {
          $(“# botao1”).click(function() {
             $(“p”).hide(“fast”);
          } );
         $(“# botao2”).click(function() {
           $(“p”).show(“slow”);
         } );
       } );
_______
Este comando pode ser aplicado diretamente à uma ID, ao invés de tag, possibilitando um melhor uso desta função.
_______

FIND E EACH
-----------
Nós usamos o comando .find para pesquisar os elementos filhos das tags, ou a própria tag. Já o comando .each determina que, para cada elemento encontrado, o comando seguinte deve ser executado.
EXEMPLO:
--------

       $(docum ent).ready(function () {
          $(“# lista_teste”).find(“li”).each(function() {
             $(this).htm l($(this).htm l() + “ olá”);
           } );
        } );
________
Esta linha de comando faz com que cada elemento definido seja alterado; alguns comandos como o .addClass já fazem isto internamente.
_______
ELSE E IF
-------------

Assim como no JavaScript e em qualquer outra linguagem programação, o uso do if e else nos ajuda a não só estender a funcionalidade, mas também as possibilidades de uso do seu código.
Podemos usar esse comando para criar novos eventos quando um outro tenha sido concluído, como por exemplo, para verificar se um formulário foi corretamente preenchido.

Exemplo:

Supondo que em um documento HTML haja um formulário, onde alguns de seus campos necessitem estar iguais, pode-se usar o seguinte código, tendo
como base que são dois campos; um com ID “campo1” e o outro com ID “campo2”, e o botão submit com ID “bot1”:

EXEMPLO:
-------
       $(docum ent).ready(function() {
           $("# bot1").click(function() {
                if ($("# cam po1").val() != $("# cam po2").val()) {
                     alert("favor preencher os cam pos corretam ente");
                } else {
                      alert("cam pos preenchidos corretam ente");
                }
           } );
         } );
_____________

A sintaxe de verificação é a mesma que a do JavaScript. Para usar o if e o else, basta indicar quais os campos (ou ID’s), e quais os dados devem ser verificados. O comando .val() indica ao navegador que o conteudo dos campos deve ser verificado. 
Note que para fazer a comparação do ID’s é necessário o uso do cifrão ($) para que o navegador não entenda isso como uma string.