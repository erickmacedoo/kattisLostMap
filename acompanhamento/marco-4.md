# Marco 4 - Adaptação e Integração

**Problema:** Kattis — Lost Map (H) | **Linguagem:** Java | **Arquivo da solução:** `src/Main.java`
 
## 1. Integração e adaptação da implementação de referência
 
A solução reutiliza classes do algs4. A lógica de todas elas foi mantida, apenas a **entrada** que foi adaptada.
 
| Classe | Situação | Papel na solução |
|---|---|---|
| `PrimMST` | **Reutilizada** (lógica intacta) | Calcula a árvore geradora mínima com `marked[]`, `distTo[]`, `edgeTo[]` e a fila de prioridade |
| `EdgeWeightedGraph` | **Reutilizada** (lógica intacta) | Guarda o grafo ponderado em listas de adjacência |
| `Edge` | **Reutilizada** | Aresta com dois vilarejos e um peso |
| `IndexMinPQ` | **Reutilizada** | Fila de prioridade indexada usada pelo Prim |
| `Bag` | **Reutilizada** | Lista usada pelo `EdgeWeightedGraph` para guardar as arestas de cada vilarejo |
| `Queue` | **Reutilizada** | Fila onde o `PrimMST.edges()` junta as arestas da árvore |
 
**Como as peças se encaixam:**
 
```
matriz (entrada) → Main → Edge + EdgeWeightedGraph (Bag) → PrimMST (IndexMinPQ, Queue) → Main → estradas (saída)
```
 
**Classes do algs4 que não foram necessárias:**
- `KruskalMST`, `LazyPrimMST` e `BoruvkaMST`: outros algoritmos de árvore geradora mínima. A escolha do Prim está no Marco 2.
- `UF`: só era usada no `check()` do `PrimMST`, que não é executado.
- `In`, `StdIn`, `StdOut`, `StdRandom` e `Stack`: só apareciam em demonstrações e em construtores que o problema não usa.

## 2. Alterações e justificativas
 
### Adaptação da entrada e da saída (código nosso, no `Main`)
 
| Alteração | Justificativa |
|---|---|
| Leitura da matriz com `StreamTokenizer` | A entrada tem até 6,25 milhões de números, e o `Scanner` seria lento demais |
| Um `Edge(i, j, distância)` para cada par `i < j` | O `PrimMST` recebe um `EdgeWeightedGraph`, e o problema entrega uma matriz. Como ela é simétrica, usar só a metade de cima evita duplicar as arestas |
| Vilarejo = índice + 1 na saída | Os vértices do grafo vão de 0 a n−1, e o problema numera de 1 a n |
| Saída ordenada, com o menor número primeiro | Mesmo formato dos exemplos do enunciado |
 
## 3. Dependências mantidas no repositório
 
| Classe | Depende de |
|---|---|
| `Main` | `EdgeWeightedGraph`, `Edge`, `PrimMST` |
| `PrimMST` | `EdgeWeightedGraph`, `Edge`, `IndexMinPQ`, `Queue` |
| `EdgeWeightedGraph` | `Bag`, `Edge` |
| `IndexMinPQ`, `Edge`, `Bag`, `Queue` | nenhuma outra classe do projeto |
 
Todas essas classes estão dentro de `src/Main.java` (551 linhas). O repositório é autocontido: precisa só do JDK, sem bibliotecas externas e sem arquivos `.jar`.
 
## 4. Execução reproduzível
 
**Ambiente:** OpenJDK 21.0.13.1 (`javac 21.0.13.1`), executando a partir da raiz do repositório.
 
**Compilação:**
```bash
javac -d out src/Main.java
```
Termina sem erro. A única mensagem é a nota `uses unchecked or unsafe operations`, que vem do código original do algs4 (criação de vetores genéricos) e não impede a compilação.
 
**Instância pequena (5 vilarejos):**
```bash
printf '5\n0 3 2 6 3\n3 0 5 9 6\n2 5 0 4 1\n6 9 4 0 5\n3 6 1 5 0\n' | java -cp out Main
```
Saída obtida (igual à esperada):
```
1 2
1 3
3 4
3 5
```
 
**Exemplo 1 do enunciado:**
```bash
printf '4\n0 1 1 2\n1 0 2 3\n1 2 0 3\n2 3 3 0\n' | java -cp out Main
```
Saída obtida (igual à esperada):
```
1 2
1 3
1 4
```
 
Os demais casos, com entrada e saída esperada, estão em `Dados/casos-de-teste.txt`.
 
**Envio ao Kattis:** enviar apenas `src/Main.java`. A classe principal é `Main`, e o nome do arquivo pode ser qualquer um. O print da submissão com o resultado fica na seção 13 do `README.md`.
