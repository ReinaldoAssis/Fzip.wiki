# Experimento - Comparação entre filas

Nesse experimento visamos demonstrar a diferença em complexidade entre as implementações de fila com lista encadeada e lista com heap.

## Implementação com lista encadeada
Aqui listaremos as funções utilizadas nessa implementação.

### newPriorityQueue
Função responsável por criar uma fila de prioridades. Não recebe nenhum argumento. Retorna uma fila onde o primeiro elemento é nulo.
```C
priorityQueue *newPriorityQueue()
{
    priorityQueue *fila = (priorityQueue *) malloc(sizeof(priorityQueue));
    fila->head = NULL;
    return fila;
}
```
#### enqueue_sh
Responsável por enfileirar um item na fila, recebe 4 argumentos: _filapt_, _v_, _p_, _comparacoes_. _filapt_ - ponteiro duplo para a estrutura fila de prioridade. _v_ - valor do item a ser inserido. _p_ - prioridade do item. _comparacoes_ - é um argumento opcional, incrementa a variavel passada _n_ vezes para cada comparação que for realizada para o enfileiramento, podemos passar um ponteiro NULO se não quisermos utiliza-lo.

```C
void enqueue_sh(priorityQueue **filapt, int v, int p, int *comparacoes)
{
    bool comp = comparacoes != NULL;

    priorityQueue *fila = *filapt;

    queueItem *item = (queueItem *)malloc(sizeof(queueItem));
    item->value = v;
    item->priority = p;

    if(fila->head == NULL)
    {
        fila->head = item;
        return;
    }

    if (fila->head != NULL && (p > fila->head->priority))
    {
        item->next = fila->head;
        fila->head = item;
    }
    else
    {
        queueItem *current = fila->head;
        while(current->next != NULL && current->next->priority > p)
        {
            if(comp) *comparacoes+=1;
            current = current->next;
        }

        item->next = current->next;
        current->next = item;
    }
    
}
```
### dequeue_sh(priorityQueue *fila)
Recebe uma fila, retira o primeiro elemento da mesma (se ela não estiver vazia) e retorna a fila sem o elemento retirado.
```C
queueItem* dequeue_sh(priorityQueue *fila)
{
    if(fila->head == NULL)
    {
        printf("Priority queue underflow\n");
        return NULL;
    }
    queueItem *item = fila->head;
    fila->head = fila->head->next;
    item->next = NULL;
    return item;
}
```
## Implementação com heap
### newHeapQueue
Cria e retorna uma heap
```C
heapQueue* newHeapQueue()
{
    heapQueue *heap = (heapQueue *) malloc(sizeof(heapQueue));
    heap->size = 0;
    return heap;
}
```


