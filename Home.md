## Explicação das principais estruturas utilizadas para o desenvolvimento dos exercícios (explicação do algoritmo em si).

### Exercício 1 — palindrome? e contador?

palindrome? normaliza a string (minúsculas e remoção de caracteres não alfabéticos) e compara com seu reverse para verificar palíndromos — operação linear no tamanho da string. contador? extrai palavras via regex e usa tally para gerar um hash de frequências; também linear no texto. Observação: as regex usadas cobrem apenas ASCII a–z; para português use normalização Unicode.
Arquivo: exercicio1/teste.rb — Executar: ruby teste.rb.

### Exercício 2 — rps_game_winner e rps_tournament_winner

rps_game_winner valida entrada e decide o vencedor de um jogo (R/P/S) usando um hash de relações ('R' => 'S', etc.), operação O(1) por jogo; empates favorecem o primeiro jogador. rps_tournament_winner percorre recursivamente a árvore binária do torneio (divide-e-conquista), resolve vencedores de subárvores e aplica rps_game_winner nos finalistas, avaliando cada confronto uma vez.
Arquivo: exercicio2/rps.rb — Executar: ruby rps.rb.

### Exercício 3 — combine_anagrams

O algoritmo normaliza (downcase), ordena os caracteres de cada palavra e usa a string ordenada como chave em um Hash que agrupa as palavras anagramas; ao final retorna grupos.values. O custo dominante é a ordenação por palavra (≈ O(k log k) por palavra). Alternativa mais rápida: chave por vetor de frequências de letras (O(k)).
Arquivo: exercicio3/combine_anagrams.rb — Executar: ruby combine_anagrams.rb.

### Exercício 4 — Dessert e JellyBean (OO)

Define Dessert com name e calories e métodos healthy? e delicious? (padrão true). JellyBean herda Dessert, adiciona flavor e sobrescreve delicious? (ex.: black licorice → false). Exemplo de uso de herança, super e sobrescrita de método para comportamento específico.
Arquivo: exercicio4/dessert.rb — Executar: ruby dessert.rb.

### Exercício 5 — attr_accessor_with_history (metaprogramação)

Método definido em Class que cria dinamicamente getters e um setter que registra um histórico (@attr_history) a cada atribuição; usa class_eval para gerar o código do setter. Boa demonstração de metaprogramação — conveniente, mas exige cuidado com class_eval, concorrência e colisões de nomes.
Arquivo: exercicio5/attr_accessor_with_history.rb — Executar: ruby attr_accessor_with_history.rb.

### Exercício 6a — Conversor de moedas (Numeric#method_missing)

Estende Numeric com method_missing para permitir chamadas estilo DSL (5.dollars) e retorna um CurrencyConverter que faz in(:euros) etc.; respond_to_missing? implementado para consistência. Abordagem fluente e legível, com advertência: method_missing pode ocultar erros e @@ compartilha estado entre classes; use testes e validação de taxas.
Arquivo: exercicio6a/currency.rb — Executar: ruby currency.rb