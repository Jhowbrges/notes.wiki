Uma expressão regular (regex) é um modo poderoso de especificar uma pesquisa, utilizando a syntax correta é possível fazer qualquer tipo de pesquisa.

_____________________________________

Padrão | Significado
[…]  Qualquer caracter único no intervalo ou conjunto especificado ([a-h]; [aeiou])
                
[^…]  Qualquer caracter único  que não esteja no intervalo ou conjunto 
especificado ([^a-h]; [^aeiou])

^ Início da string (fora dos colchetes); Negação (dentro dos colchetes)

$ Fim da string

a|b|c Alternação (a ou b ou c) (caractere pipe – |)
               
'*' Zero ou mais ocorrências do elemento precedente

'+' Uma ou mais ocorrências do elemento precedente
 
{n} N instâncias do elemento precedente
    
{m,n} De M até N instâncias do elemento precedente

_______
EXEMPLO:

         SELECT vc_nome_livro
         FROM tb_Livro
         WHERE vc_nome_livro REGEXP hello/world;
__________
Nesse caso, a pesquisa retornara todos os resultados que contenham tanto a sting hello, quanto as que tenham a string world.
_________
EXEMPLO II:

         SELECT vc_nome_livro
         FROM tb_Livro
         WHERE vc_nome_livro REGEXP '^[FS]';
___________
No caso do exemplo acima, a query retornará livros que iniciem com uma das letras F ou S.
___________
EXEMPLO III:

         SELECT vc_nome_livro
         FROM tb_Livro
         WHERE vc_nome_livro REGEXP '^[^FS]';
_____________
O resultado da query retornará livros cujo o as iniciais não sejam as letras F ou S.
_________
EXEMPLO IV:

         SELECT vc_nome_livro
         FROM tb_Livro
         WHERE vc_nome_livro REGEXP '[ng]$';
__________
O resultado da query retornará livros que terminem com as letras n ou g.
__________

EXEMPLO V:

         SELECT vc_nome_livro
         FROM tb_Livro
         WHERE vc_nome_livro REGEXP  '^[FS]|Mi';
__________
O resultado da query, retorna livros com as iniciais F ou S, ou também livros que possuam a sequencia de caracteres Mi.
Exemplo de retorno:
http://www.bosontreinamentos.com.br/wp-content/uploads/2013/11/SQL-REGEXP-Express%C3%A3o-regular-MySQL-04.png
___________

