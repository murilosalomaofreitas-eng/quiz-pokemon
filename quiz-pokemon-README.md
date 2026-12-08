# Quem é esse Pokémon? (Quiz)

Quiz em que aparece a silhueta de um Pokémon e você escolhe entre 4 nomes.

## Respostas para o professor
1. **Página principal:** `index.html`.
2. **Onde chama a API:** em `index.html`, na função `buscarPokemon(id)`, na linha com `fetch(API_URL + id)`. Ela é chamada 4 vezes por rodada, dentro de `novaRodada()`.
3. **API usada:** PokeAPI — https://pokeapi.co
4. **O que faz:** sorteia 4 Pokémon da 1ª geração, mostra a imagem de um deles escondida, e o jogador tenta acertar o nome. Mantém o placar de acertos.

## Como rodar
Abra o `index.html` no navegador.
