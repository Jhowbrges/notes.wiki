**SARGABLE** é resultado da contração de *Search* e argument acrescido do sufixo *able*. Significa que a construção do código possibilita a utilização de operações *seek* em **ÍNDICES** (caso existam), para acelerar a busca na tabela.

EXEMPLO:
-----
 Supondo a existência de uma tabela de promissórias e que se queira obter relação de promissórias que tenham sido pagas nos últimos 10 dias. Considerando-se os seguintes códigos:

       declare @Hoje date;
       set @Hoje= cast (current_timestamp as date);

       SELECT Nome, DataPag, Valor
       from dbo.tbPromissoria
       where datediff (day, DataPag, @Hoje) < 10;

O código possui predicado que não é sargable.

       datediff (day, DataPag, @Hoje) < 10
________

        declare @Hoje date;
        set @Hoje= cast (current_timestamp as date);

        SELECT Nome, DataPag, Valor
        from dbo.tbPromissoria
        where DataPag > dateadd (day, -10, @Hoje);

Já o predicado deste é sargable.

      DataPag > dateadd (day, -10, @Hoje)
________

Mas como identificar se um predicado é (ou não) sargable? Há algumas situações que geralmente tornam o predicado **non sargable**:

- coluna da tabela utilizada dentro de uma função;
- coluna da tabela faz parte de uma expressão;
- presença do conector OR para indicar valores diversos de uma mesma coluna

*Se o predicado não pode ser indexado, então provavelmente ele não é sargable.*  Sendo assim, no SQL Server é possível criar o índice abaixo?

      CREATE INDEX I2_tbPro on dbo.tbPromissoria ( datediff (day, DataPag, 
      @Hoje) );