# TCC_Checkers Wiki

## Descrição breve das classes do projeto

### Tabuleiro
Classe criada para emular um tabuleiro de damas. Nela existem funções como:
1. Verificação de se um **Movimento** é válido ou não;
1. A execução de um movimento no tabuleiro que está sendo jogado;
1. Coroação de dama;
1. Exibição do tabuleiro num formato de fácil visualização;
1. Inversão do tabuleiro para que o mesmo seja visto do ponto de vista do adversário;
1. Transformação do tabuleiro em um array;

### Casa
Classe que emula uma casa do **Tabuleiro**. Classe feita para que a visualização e uso de **Movimentos** seja mais fácil de se visualizar. Converte algo como `a 6` nos valores corretos do vetor do **Tabuleiro**.
**Atenção: vale notar que a parte numeral de casa está sendo lida como um vetor normal de python, ou seja, ela começa em 0 e vai até 7.**

### Movimento
Classe que emula um movimento. Apenas possui duas casas: a **casaInicial** do movimento e a **casaFinal** de um movimento.

### GerenciadorDeTabuleiros
Classe auxiliar feita, principalmente, para calcular todos os **Movimentos** possíveis para o **Jogador** dado um **Tabuleiro** inicial.

### Jogador
Classe que possui a rede neural usada para tomar as decisões. É possível tanto iniciá-la aleatoriamente quanto usando uma rede neural já carregada. Esta classe também seleciona a melhor jogada a ser feita dado um **Tabuleiro** de entrada.

### Partida
Classe que, dado dois **Jogadores**, coloca os mesmos para jogar uma **Partida** de damas a partir de um **Tabuleiro** inicial. Ela também decide se o jogo foi empate, vitória do jogador 1 ou vitória do jogador 2.

### Campeonato
Classe que, dado uma lista de **Jogadores**, inicia várias rodadas de **Partidas** selecionando **Jogadores** para jogarem entre si aleatoriamente em cada **Partida**.

### SeletorNatural
Classe que faz toda a parte do algoritmo genético do código. Desde:
1. Selecionar os **Jogadores**;
1. Criar as mutações;
1. Iniciar novos **Campeonatos** a cada nova geração;
1. Verificar se o algoritmo genético ainda está gerando melhores jogadores a cada geração que passa

### Treinamento
Código que inicia o treinamento dos **Jogadores** ao longo das gerações.

### CampeonatoEntreTimes
Classe que recebe a lista de **Jogadores** originais e **Jogadores** novos e coloca para competir um "time" contra o outro com a intenção de avaliar se o algoritmo genético está gerando **Jogadores** melhores a cada nova geração.

### JogadorHumano
Classe que cria um jogador humanno que pode fazer jogadas no **Tabuleiro**

### PartidaHumano
Classe que recebe um **JogadorHumano** e um **Jogador** e executa uma partida entre ambos.

### PartidaEntreHumanEComputador
Código que carrega o **Jogador** e inicia a **PartidaHumano** entre um **Jogador** e um **JogadorHumano**.

### Variaveis Globais
Classe que contém variáveis úteis ao longo de vários códigos, como a variável com o valor da representação numeral de um peão, inimigo, etc. no array do **Tabuleiro**.   
Também contém o tabuleiro inicial de um jogo definido e alguns tabuleiros de teste que podem ser utilizados no teste de módulos diferentes.