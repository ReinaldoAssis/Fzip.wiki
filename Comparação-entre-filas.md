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
Responsável por enfileirar um item na fila, recebe 4 argumentos: _filapt_, _v_, _p_, _comparacoes_. _filapt_ - ponteiro duplo para a estrutura fila de prioridade. _v_ - valor do item a ser inserido. _p_ - prioridade do item. _comparacoes_ - é um argumento opcional, incrementa a variável passada _n_ vezes para cada comparação que for realizada para o enfileiramento, podemos passar um ponteiro NULO se não quisermos utiliza-lo.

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
Cria e retorna uma heap com tamanho 0
```C
heapQueue* newHeapQueue()
{
    heapQueue *heap = (heapQueue *) malloc(sizeof(heapQueue));
    heap->size = 0;
    return heap;
}
```
### get_parent_index
Têm como parâmetros uma heap e um inteiro i.
Retorna metade do tamanho.
```C
int get_parent_index(heapQueue *heap, int i)
{
    return i/2;
}
```
### get_left_index
Parâmetros: heap e um inteiro i.
Retorna o dobro de i
```C
int get_left_index(heapQueue *heap, int i)
{
    return 2*i;
}
```
### get_right_index
Parâmetros: heap e um inteiro i.
Retorna o dobro de i mais 1.
```C
int get_right_index(heapQueue *heap, int i)
{
    return 2*i+1;
}
```
### item_of
Recebe uma heap e um inteiro i.
Retorna o elemento da posição i.
```C
int item_of(heapQueue *heap, int i)
{
    return heap->data[i];
}
```
### enqueue_heap
Recebe 3 argumentos: uma heap (a fila de prioridade), o item a ser enfileirado e o número de comparações realizadas para inserir o item.
Responsável por enfileirar um item.
```C
void enqueue_heap(heapQueue *heap, int item, int *comparacoes)
{
    bool comp = comparacoes != NULL;

    if (heap->size >= MAX_HEAP_SIZE) {
        
        printf("Heap overflow!\n");
        exit(1);

    } else {

        heap->data[++heap->size] = item;

        int key_index = heap->size;
        int parent_index = get_parent_index(heap, heap->size);

        //printf("!! atual %d parent %d\n",key_index,parent_index);
        //parent_index >= i.e 'enquanto não for a root'
        while (parent_index >= 1 &&
        heap->data[key_index] > heap->data[parent_index]) {
            if(comp) *comparacoes+=1;

            //a função swap estava se comportando de alguma forma errada
            //fazendo o swap 'manualmente' aqui dentro da função resolveu o problema
            //swap(&heap->data[key_index], &heap->data[parent_index]);
            int aux = heap->data[key_index];
            heap->data[key_index] = heap->data[parent_index];
            heap->data[parent_index] = aux;
            key_index = parent_index;
            parent_index = get_parent_index(heap, key_index);

        }
    }
}
```
### max_heapify
São passados dois argumentos uma heap e um inteiro i.
Responsável por manter a propriedade da heap selecionando o maior elemento da mesma.
```C
void max_heapify(heapQueue *heap, int i)
{
    int largest;
    int left_index = get_left_index(heap, i);
    int right_index = get_right_index(heap, i);

    if (left_index <= heap->size && heap->data[left_index] > heap->data[i]) 
    {
        largest = left_index;
    } 
    else 
        largest = i;

    if (right_index <= heap->size && heap->data[right_index] > heap->data[largest]) 
        largest = right_index;
    
    if (heap->data[i] != heap->data[largest]) 
    {
        //swap(&heap->data[i], &heap->data[largest]);
        int aux = heap->data[i];
        heap->data[i] = heap->data[largest];
        heap->data[largest] = aux;
        max_heapify(heap, largest);
    }
}
```
### dequeue_heap
Recebe uma heap.
Tem como finalidade retirar o primeiro item da heap.
Retorna o item retirado.
```C
int dequeue_heap(heapQueue *heap)
{
    if (heap->size <= 0) {
        printf("Heap underflow!\n");
        return -1;
    }
    
    int item = heap->data[1];
    heap->data[1] = heap->data[heap->size];
    heap->size--;

    // printf("Max heapify em %d\n",heap->data[1]);

    max_heapify(heap, 1);
    return item;
   
}
```



