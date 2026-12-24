# Sorteio MD3

Aplicação web simples para sortear participantes em uma disputa MD3. O sorteio acontece automaticamente e o participante que alcançar três vitórias primeiro vence.

## Recursos

- Adicionar participantes pelo nome; nomes duplicados não são aceitos.
- Remover participantes antes de iniciar ou depois de reiniciar a disputa.
- Animar o destaque entre os participantes até apontar o sorteado da rodada.
- Contar as vitórias de cada participante até `3 / 3`.
- Mostrar o resultado e o histórico de sorteios.
- Sortear novamente mantendo a lista de participantes.
- Resetar a partida e limpar a lista.

## Como usar

1. Abra a [aplicação online](https://licandarker.github.io/Sorteio-Md3/) ou baixe o repositório e abra `index.html` (ou `md3.html`) em um navegador moderno.
2. Digite o nome de cada competidor e clique em **Adicionar**. Também é possível pressionar Enter. São necessários pelo menos dois participantes.
3. Clique em **INICIAR MD3**. O destaque percorre os participantes e para no sorteado; só então a vitória é somada e registrada no histórico.
4. A disputa termina quando alguém alcança três vitórias.
5. Clique em **SORTEAR NOVAMENTE** para zerar placar e histórico e começar outra disputa com os mesmos participantes.
6. Clique em **RESETAR** para limpar a lista e começar do zero.

## Tecnologias

- HTML
- CSS
- JavaScript puro

Não é necessário instalar dependências nem executar um processo de build.