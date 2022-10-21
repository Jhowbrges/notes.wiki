Artigo 35 comandos Linux que todo usuário deve conhecer:
https://www.hostinger.com.br/tutoriais/comandos-linux

______________
Anotarei os comando uteis, que não utilizo com tanta frequência, para eu poder consultar, quando for necessário.
___________
Comando pwd
-------------
Use o comando pwd para encontrar o caminho para o diretório atual (da pasta) em que você está.
___________
Comando cat
-------------------
Imprime na tela o conteúdo do arquivo. 
Exemplo: cat index.php
(prefiro utilizar o vi index.php) mas há situações em que o cat é útil.
______________________
Comando mv
---------------------
Várias vezes eu já fiz uma cópia 'cp'do arquivo com o nome que eu queria e depois removi 'rm' o arquivo anterior, para RENOMEAR o arquivo.
era só ter utilizado o comando 'mv' para renomear.
_______________________

Comando touch
-------------
O comando touch permite criar novos arquivos em branco através de uma linha de comando. Como exemplo, digite touch /home/username/Documents/Web.html para criar um arquivo HTML chamado Web dentro do diretório Documents.
(Também é possível utilizar pra alterar a data de atualização de um arquivo já existente).
________________________
Comando locate
-----------------------
A gente pode utilizar o comando locate, para localizar um arquivo pelo nome.
_______________________
Comando wget
----------------
Utilizado pra baixar um arquivo da internet.
Basta usar o comando wget e acrescentar o link de download. https://baixaoarquivo.com.br/kosnfsjkdnf243342, por exemplo.
_____________________
Comando Tail
-------------------------
O comando tail mostra as 10 ultimas linhas do arquivo, podendo ser alterado o numero de linhas com o subcomando -n: tail -n 5 nome_do_aquivo.php
O comando tail pode ser muito útil pra acompanhar logs em tempo real, por exemplo: tail -f /var/log/apache2/error.log
O subcomando -f faz com que o log de erro seja atualizado em tempo real no terminal.
__________________________
Comando Head
------------------
Este comando é o oposto do tail, ele mostra as 10 primeiras linhas de um arquivo, por padrão. Pode-se alterar o numero de linhas com o subcomando -n.
head -n 3 nome_do_arquivo.php