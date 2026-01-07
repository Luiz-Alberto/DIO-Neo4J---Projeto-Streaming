Projeto em Grafos de um Serviço em Streaming, com os seguintes nós:
Usuário
Pessoa (que armazena dados dos atores e diretores)
Filme
Serie
Gênero

Onde esses nós se relacionam da seginte forma:
Filme é DO_GENERO no nó Gênero
Série é DO_GENERO no nó Gênero
Usuário ASSISTIU em uma data o Filme
Usuário ASSISTIU em uma data o episódio a Série
Pessoa (Diretor) DIRIGIU um Filme ou uma Série
Pessoa (Ator) ATUOU em um Filme ou uma Série
