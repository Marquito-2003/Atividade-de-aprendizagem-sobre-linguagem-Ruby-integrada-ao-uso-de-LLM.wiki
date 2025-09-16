## Explicação das principais estruturas utilizadas para o desenvolvimento dos exercícios (explicação do algoritmo em si).

### Exercício 1 — palindrome? e contador?

A principal estrutura usada é a string como sequência de caracteres e operações de normalização (métodos downcase, gsub, scan). Em palindrome? o algoritmo primeiro normaliza a entrada removendo caracteres não alfabéticos e convertendo tudo para minúsculas; em seguida compara a string limpa com sua inversa (s == s.reverse). Essa é uma verificação direta, linear no tamanho da string, e simples de implementar. Em contador? a estrutura central é um array de palavras extraídas por regex e um hash para acumular frequências: scan gera as palavras, tally calcula o mapa palavra→contagem. O algoritmo percorre o texto uma vez (linear) e produz um hash com contagens por palavra. Observações práticas: as regex usadas cobrem apenas ASCII a–z; para suportar português convém normalização Unicode e \p{L}.

### Exercício 2 — rps_game_winner e rps_tournament_winner

As estruturas principais são arrays aninhados (para representar jogadores e a árvore do torneio) e um hash (relacoes) para lookup rápido das regras que determinam quem derrota quem. rps_game_winner valida pré-condições (lança exceções quando necessário), desempacota jogadores e usa o hash de relações para decidir o vencedor em O(1): empates favorecem o primeiro; caso contrário, verifica se a jogada do primeiro derrota a do segundo. rps_tournament_winner trata o torneio como uma árvore binária e aplica uma solução recursiva (divide-e-conquista): se o nó for uma partida chama rps_game_winner, senão resolve recursivamente vencedor esquerdo e direito e os confronta. O custo total é linear no número de partidas (cada jogo é avaliado uma vez); a recursão exige entrada bem-formada.

### Exercício 3 — combine_anagrams

As estruturas centrais são strings, arrays e um hash onde a chave é a forma canônica da palavra. O algoritmo transforma cada palavra em uma chave canônica ordenando seus caracteres após downcase — essa chave identifica a classe de anagramas — e insere a palavra no array associado a essa chave no hash (grupos[chave] << palavra). No final grupos.values devolve os grupos. A operação dominante é a ordenação de caracteres por palavra (≈ O(k log k) por palavra de tamanho k); alternativa mais eficiente é gerar uma chave por contagem de letras (vetor de frequências) em O(k).

### Exercício 4 — Dessert e JellyBean (OO)

Aqui a principal estrutura é a classe/objeto: Dessert encapsula estado (name, calories) e comportamento (healthy?, delicious?). JellyBean demonstra herança — reutiliza a inicialização de Dessert via super, adiciona o atributo flavor e sobrescreve delicious? para tratar um caso específico. O algoritmo é simplesmente a delegação de responsabilidade: comportamentos comuns ficam na superclasse e variações específicas na subclasse, facilitando manutenção e extensão. Pontos práticos: attr_accessor gera automaticamente getters/setters e super garante consistência da inicialização.

### Exercício 5 — attr_accessor_with_history (metaprogramação)

A estrutura-chave é a metaprogramação em Ruby: definir métodos dinamicamente dentro da classe Class usando class_eval. O método cria getters e um setter que mantém @attr_history (um array) registrando todos os valores atribuídos — assim cada objeto tem seu próprio histórico de atribuições. O algoritmo do setter: inicializar o histórico se necessário, anexar o novo valor e atribuir a variável de instância. Esse padrão oferece API conveniente, mas exige cautela com class_eval (possível injeção), com variáveis de classe/instância e com concorrência.

### Exercício 6a — Conversor de moedas (Numeric#method_missing)

As estruturas envolvidas são extension points da linguagem (Numeric), um hash de taxas (@@currencies) e um objeto auxiliar CurrencyConverter. O algoritmo usa method_missing para interceptar chamadas estilo DSL (por exemplo 5.dollars): remove plural, checa se a moeda existe e converte o valor para uma representação canônica (dólares) encapsulada no CurrencyConverter. O método in(target) realiza a conversão inversa dividindo pelo rate. Também implementa respond_to_missing? para compatibilidade com reflexão. Vantagem: sintaxe fluente e legível; desvantagem: method_missing pode mascarar erros de digitação e @@ compartilha estado entre classes.

### Exercício 6b — String#contador

O código estende a classe String adicionando o método contador que normaliza a string com downcase, extrai palavras por regex (scan(/\b[a-z]+\b/)) e usa tally para retornar um Hash com as contagens de cada palavra. As estruturas principais são a própria String, a expressão regular para tokenização e o Hash resultante; o algoritmo percorre o texto uma vez (complexidade linear) e é direto de implementar. Observação prática: a regex usa apenas a–z ASCII — para suportar português use \p{L} e normalização Unicode (unicode_normalize) antes do scan.
Arquivo: exercicio6b/string_contador.rb — Executar: ruby string_contador.rb.

### Exercício 6c — Enumerable#palindrome?

A extensão adiciona palindrome? ao módulo Enumerable: converte o enumerável em array (to_a) e compara com sua versão invertida (arr == arr.reverse). As estruturas principais são Enumerable/Array e a comparação direta de sequência; o algoritmo é simples e tem custo O(n) em tempo e espaço porque materializa to_a. É apropriado para enumeráveis finitos; para grandes coleções ou streams infinitos preferem-se algoritmos com dois ponteiros (sem construir o array) quando possível, embora isso exija acesso indexado ou armazenamento parcial.
Arquivo: exercicio6c/enumerable_palindrome.rb — Executar: ruby enumerable_palindrome.rb.