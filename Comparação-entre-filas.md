# Experimento - Comparação entre filas

Nesse experimento visamos demonstrar a diferença em complexidade entre as implementações de fila com lista encadeada e lista com heap.

## Implementação com lista encadeada
Aqui listaremos as funções utilizadas nessa implementação.

### newPriorityQueue
Função responsável por criar uma fila de prioridades. Não recebe nenhum argumento. Retorna uma fila onde o primeiro elemento é nulo.
```C
priorityQueue *newPriorityQueue();
```
#### enqueue_sh
Responsável por enfileirar um item na fila, recebe 4 argumentos: _filapt_, _v_, _p_, _comparacoes_. _filapt_ - ponteiro duplo para a estrutura fila de prioridade. _v_ - valor do item a ser inserido. _p_ - prioridade do item. _comparacoes_ - é um argumento opcional, incrementa a variável passada _n_ vezes para cada comparação que for realizada para o enfileiramento, podemos passar um ponteiro NULO se não quisermos utiliza-lo.

```C
void enqueue_sh(priorityQueue **filapt, int v, int p, int *comparacoes);
```
### dequeue_sh(priorityQueue *fila)
Recebe uma fila, retira o primeiro elemento da mesma (se ela não estiver vazia) e retorna a fila sem o elemento retirado.
```C
queueItem* dequeue_sh(priorityQueue *fila);
```
## Implementação com heap
### newHeapQueue
Cria e retorna uma heap com tamanho 0
```C
heapQueue* newHeapQueue();
```
### get_parent_index
Têm como parâmetros uma heap e um inteiro i.
Retorna metade do tamanho.
```C
int get_parent_index(heapQueue *heap, int i);
```
### get_left_index
Parâmetros: heap e um inteiro i.
Retorna o dobro de i
```C
int get_left_index(heapQueue *heap, int i);
```
### get_right_index
Parâmetros: heap e um inteiro i.
Retorna o dobro de i mais 1.
```C
int get_right_index(heapQueue *heap, int i);
```
### item_of
Recebe uma heap e um inteiro i.
Retorna o elemento da posição i.
```C
int item_of(heapQueue *heap, int i);
```
### enqueue_heap
Recebe 3 argumentos: uma heap (a fila de prioridade), o item a ser enfileirado e o número de comparações realizadas para inserir o item.
Responsável por enfileirar um item.
```C
void enqueue_heap(heapQueue *heap, int item, int *comparacoes);
```
### max_heapify
São passados dois argumentos uma heap e um inteiro i.
Responsável por manter a propriedade da heap selecionando o maior elemento da mesma.
```C
void max_heapify(heapQueue *heap, int i);
```
### dequeue_heap
Recebe uma heap.
Tem como finalidade retirar o primeiro item da heap.
Retorna o item retirado.
```C
int dequeue_heap(heapQueue *heap);
```



