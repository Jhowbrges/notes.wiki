O CASE simula um switch em um banco de dados MySQL.

Pode ser utilizado livre, dentro de uma estrutura como por exemplo uma procedure, ou mesmo em uma consulta SELECT

Um CASE possui basicamente duas sintaxes, como pode ser visto abaixo.

Primeiro formato de declaração: case_value.

O case_value é uma condição que será devidamente comparada em cada cláusula WHEN até que um deles atenda. Quando um valor igual é encontrado, a cláusula THEN correspondente é executada.

Se nenhum valor igual for encontrado, a cláusula ELSE será executada por padrão, caso haja um ELSE definido.

EXEMPLO:
--------------------------------

Vamos criar uma tabela e inserir dados nela:

     CREATE TABLE `tb_cliente` (
    `id_cliente` bigint(20) NOT NULL AUTO_INCREMENT,
    `vc_nome` varchar(400) NOT NULL,
    `int_idade` int(11),
    PRIMARY KEY  (`vc_cliente`)
     );

     INSERT INTO `tb_cliente` (`vc_nome`, `int_idade`) VALUES
    ('Claudeci Goularte', 34),
    ('Noah Goularte', 3),
    ('Maria Eduarda', NULL);

   
_________________
Então faremos um select para entender os dados que incluimos:

      SELECT * FROM tb_cliente;

    +--------+-------------------+------+
    | id_cliente | vc_nome | int_idade  |
    +--------+-------------------+------+
    |      1 | Claudeci Goularte |   34 |
    |      2 | Noah Goularte     |    3 |
    |      3 | Maria Eduarda     | NULL |
    +--------+-------------------+------+
______________
Digamos que desejamos saber, dos clientes cadastrados, quais são maior de idade. Então, podemos utilizar o CASE em nossa consulta, da seguinte forma:

        SELECT id_cliente, vc_nome, int_idade, 
        CASE 
        WHEN int_idade >= 18 THEN 'Maior de idade' 
        ELSE 'Menor de idade'
        END AS idadef
        FROM tb_cliente;

       +--------+-------------------+------+----------------+
       | id_cliente | vc_nome  | int_idade  | idadef        |
       +--------+-------------------+------+----------------+
       |      1 | Claudeci Goularte |   34 | Maior de idade |
       |      2 | Noah Goularte     |    3 | Menor de idade |
       |      3 | Maria Eduarda     | NULL | Menor de idade |
       +--------+-------------------+------+----------------+
________________
Observe que o valor NULL, foi considerado na consulta, como menor de idade, pois não corresponde à condição de age > 18. Podemos nestes casos adicionar mais condições que atendam ao esperado.

     SELECT id_cliente, vc_nome, int_idade, 
     CASE 
     WHEN int_idade >= 18 THEN 'Maior de idade' 
     WHEN int_idade < 18 THEN 'Menor de idade' 
     ELSE 'Não informado'
     END AS agef
     FROM tb_cliente;

     +--------+-------------------+------+----------------+
     | client | name              | age  | agef           |
     +--------+-------------------+------+----------------+
     |      1 | Claudeci Goularte |   34 | Maior de idade |
     |      2 | Noah Goularte     |    3 | Menor de idade |
     |      3 | Maria Eduarda     | NULL | Não informado  |
     +--------+-------------------+------+----------------+