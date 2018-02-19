A modelagem do banco de dados foi feita pensando em uma otimização no armazenamento e busca por dados resultando no formato que vemos na figura abaixo: 

![db_model](https://github.com/DavidMoura07/venha-para-es-palma-mao/blob/750795/bd/bdmodel.png)

Optou-se por não se utilizar CPF ou Código de concursos como chaves primárias para dar maior versatilidade ao banco, além disso foram considerados varchar por serem dados não quantitativos e que eventualmente podem receber algum tipo de caracter não numérico.

A nomenclatura dos campos das tabelas foi feita da seguinte forma: nomedatabela_nomedocampo_tipodocampo.

