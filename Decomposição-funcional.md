# Decomposição funcional
## Descobrindo métodos através dos casos de uso. 
### caso de uso -> ações -> ações internas -> métodos

* Trocar cenário:
  * Listar Próximos cenários
    - pega lista de cenários do cenário atual
    - disponibiliza os mesmos em uma lista para escolha
  * Instanciar caminhos escolhidos
    - carrega o cenário escolhido
    - carrega a imagem do cenário atual para os jogadores
  * Adicionar novo cenário no histórico
    - anuncia mudança do cenário no histórico
* Adicionar Monstro na história:
  * Listar monstros
    - Captura do banco a lista de monstros
    - Lista ao mestre a lista de monstros disponíveis
  * Instanciar Monstro
    - Carregar monstro do banco de dados
    - calcular ficha de acordo com o nível escolhido
  * Adicionar monstro ao histórico
    - anunciar a entrada do monstro ao histórico
  * Adicionar imagem do monstro ao cenário
    - carregar a imagem do monstro na memória
    - Calcular a quantidade de monstro selecionada e determinar local apropriado
* Recompensar Jogadores:
  * Listar recompensas
  * Adicionar recompensas ao jogador escolhido
  * Adicionar esta ação ao histórico do jogador
