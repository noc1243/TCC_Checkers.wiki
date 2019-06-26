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
Classe que emula um movimento. Apenas possui duas **Casas**: a **casaInicial** do movimento e a **casaFinal** de um movimento.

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
1. Verificar se o algoritmo genético ainda está gerando melhores **Jogadores** a cada geração que passa.

### Treinamento
Código que inicia o treinamento dos **Jogadores** ao longo das gerações.

### CampeonatoEntreTimes
Classe que recebe a lista de **Jogadores** originais e **Jogadores** novos e coloca para competir um "time" contra o outro com a intenção de avaliar se o algoritmo genético está gerando **Jogadores** melhores a cada nova geração.

### JogadorHumano
Classe que cria um jogador humanno que pode fazer jogadas no **Tabuleiro**.

### PartidaHumano
Classe que recebe um **JogadorHumano** e um **Jogador** e executa uma partida entre ambos.

### PartidaEntreHumanoEComputador
Código que carrega o **Jogador** e inicia a **PartidaHumano** entre um **Jogador** e um **JogadorHumano**.

### Variaveis Globais
Classe que contém variáveis úteis ao longo de vários códigos, como a variável com o valor da representação numeral de um peão, inimigo, etc. no array do **Tabuleiro**.   
Também contém o tabuleiro inicial de um jogo definido e alguns tabuleiros de teste que podem ser utilizados nos testers de módulos diferentes.

## Testers
Além das classes e arquivos principais, também existem arquivos que começam com a palavra **tester**. Esses arquivos foram feitos com a intenção de testar módulos/classes separadas do código. A seguir uma breve descrição dos mesmos:

### tester.py
Código para qualquer teste aleatório feito. Não possui nada definido e pode ser mudada a qualquer momento.

### tester_calcula_movimentos_possiveis.py
Código feito para verificar o funcionamento do cálculo de movimentos possíveis do **GerenciadorDeTabuleiros**.

### tester_campeonato.py
Código feito para verificar o funcionamento de um **Campeonato** completo com **Jogadores** criados na hora.

### tester_inversao_de_tabuleiro.py
Código feito para testar se a inversão de um **Tabuleiro** está funcionando corretamente ou se tem algum problema nesta parte do código.

### tester_movimento_tabuleiro.py
Código feito para testar se é possível enviar um **Movimento** para o **Tabuleiro** que funcione caso seja possível ou seja recusado caso seja impossível de realizar.

### tester_multiprocessing.py
Código feito para testar toda a parte de multi threading do código. No momento ainda é um código que pode ser muito mudado e sem muitos testes de fato definidos.

### tester_partida.py
Código feito para testar a **Partida** entre dois **Jogadores** mostrando jogada a jogada o estado do **Tabuleiro**.

### tester_partida_jogadores_selecionados.py
Código feito para testar a **Partida** entre dois **Jogadores** selecionados e ver qual o resultado da partida. Também mostra o estado do **Tabuleiro** jogada a jogada.

### tester_partidas_com_filho.py
Código feito para testar se um jogador "filho" está se diferenciando do pai. Ele cria o Pai, gera um filho a partir da classe **SeletorNatural**, coloca os dois pra jogar e mostra o resultado da partida e quantas jogadas levaram.        
Serve para verificar se uma mutação está sendo efetiva em diferenciar um pai de um filho e para mostrar a quantidade de mutações possíveis geradas a partir do resultado das partidas e o número de rodadas da partida.

### tester_pontuacao_apos_partida.py
Código feito para verificar se a pontuação de fit de um **Jogador** foi alterada de forma codizente depois de uma partida.

### tester_reproducao.py
Código feito para verificar se a reprodução de um **Jogador** está ocorrendo.

### tester_seleciona_melhor_jogada.py
Código feito para testar a jogada escolhida por um **Jogador** criado na hora a partir de um **Tabuleiro** decidido no código. A cada nova jogada que o **Jogador** acha ser a melhor enquanto ainda está no processo de descobrir a melhor, ele printa o **Tabuleiro** decidido e o valor do fit que foi obtido a partir dessa jogada. Não são printados todos os **Tabuleiros** nem seus fits na versão atual.

### tester_seleciona_melhor_jogada_jogador_existente.py
Código que faz a mesma coisa do tester anterior, mas para um **Jogador** carregado a partir de um modelo já treinado.

### tester_valor_predict_jogador.py
Código que calcula e mostra o valor de predict que um jogador dá para um **Tabuleiro** solto.
Código feito para testar a a rede neural gerada de um **Jogador**.