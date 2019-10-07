Para a criação do banco de dados deste projeto no MySQL usa-se o comando CREATE DATABASE 'nomedobanco'. A seguir criaremos um banco de dados chamado 'igovti_ajustado': 
* CREATE DATABASE igovti_ajustado.
Por se tratar de um novo banco de dados, ele estará obviamente vazio. A criação das tabelas já exigirá do operador um conhecimento um pouco mais avançado sobre tipos de dados e algumas opções de sintaxe do software em questão.
Apresentaremos a seguir um exemplo de criação de uma tabela no nosso banco criado:

* CREATE TABLE `origem` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `universidade` CHAR NOT NULL,
  `sigla` CHAR NOT NULL,
  `estado` CHAR NOT NULL,
  `municipio` CHAR NOT NULL, 
  PRIMARY KEY (id)
) ENGINE=innodb DEFAULT CHARSET=utf8;
COMMIT;

Se quisermos ver a estrutura da tabela criada, basta usarmos o comando DESC "origem". O MySQL mostrará a descrição dos campos, o tipo de dado — se numérico, carácter, lógico — se é um campo que aceita valores nulos, se é uma chave da tabela e se tem um valor default. Todas essas informações e outras opções avançadas podem ser explicitadas no comando de criação da tabela.
Para inserir dados na tabela as informações devem ser coerentes com a estrutura. Isto é, não podemos exceder o tamanho do campo, nem inserir caracteres quando o tipo do campo é numérico.
No caso de campos de caracteres, é possível inserir números, bem como alguns caracteres especiais. Vejamos o comando:

* INSERT INTO pergunta(codigo, area, pergunta) values ('1.1-C','Liderança','A organização realiza avaliações sobre a definição e compreensão dos papéis e responsabilidades organizacionais');
Esse comando vai inserir uma linha na tabela com os valores respectivamente descriminados. Note as aspas obrigatórias em campos tipo carácter. Mesmo o primeiro valor referente ao código da pergunta no formulário original, ele foi definido como carácter na criação da tabela.
