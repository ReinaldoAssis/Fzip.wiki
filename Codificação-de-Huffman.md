# Codificação de Huffman

## Huffman Tree
#### new_hufftree_node
Cria um novo nó de uma árvore huffman. Recebe _frequency_, _value_, _left_, _right_.
```C
//Creates a new huffman tree node
//@param frequency: byte frequency/priority
//@param value: byte value
//@param left: left branch
//@param right: right branch
//@return hufftree_node root
hufftree_node *new_hufftree_node(long long int frequency, unsigned char value, hufftree_node *left, hufftree_node *right);
```

#### parse_to_tree
Cria a árvore de huffman a partir de da fila de prioridade. Recebe _heap_.
```C
//Builds the huffman tree from a priority queue
//@param heap: priority queue
//@return hufftree_node root
hufftree_node *parse_to_tree(huffheapQueue *heap);
```

#### write_hufftree
Escreve a árvore para um arquivo. Recebe _root_ e _f_.
```C
//writes huffman tree to file
//@param root: huffman tree
//@param f: output file
void write_hufftree(hufftree_node *root, FILE *f);
```

#### find_hufftree_size
Escreve o tamanho da árvore de huffman pelo ponteiro _size_ (long long int), também recebe _root_ (árvore de huffman).
```C
//finds huffman tree size
//@param root: huffman tree
//@param size: pointer to long long int
void find_hufftree_size(hufftree_node *root, long long int *size);
```

#### is_leaf
Testa se o nó em questão é uma folha, retorna true or false.
```C
//checks if node is a leaf
//@param node: huffman tree node
//@return bool
bool is_leaf(hufftree_node *node);
```

## Huffman priority queue

#### newHuffQueue
Aloca uma nova fila de prioridade (com heap).
```C 
//@return priority queue
huffheapQueue *newHuffQueue();
```

#### newHeapNode
Aloca um novo nó de huffman.
```C
//@param value: byte value
//@param priority: byte's frequency
//@return huffmantree_node
hufftree_node* newHeapNode(char value, int priority);
```

#### huff_enqueue
Responsável por alocar e enfileirar um nó na fila. Recebe _heap_, _value_, _priority_. Com os argumentos de _value_ e _priority_ a função cria um novo nó de huffman e o enfileira.
```C
//@param heap: priority queue
//@param value: byte' value
//@param priority: byte's frequency
void huff_enqueue(huffheapQueue *heap, char value, int priority);
```

#### huff_enqueue_from_node
Similar a função _huff_enqueue_, é responsável por enfileirar um nó já existente a fila. Recebe _heap_ e _node_.
```C
//@param heap: priority queue
//@param node: huffman tree node to be enqueued
void huff_enqueue_from_node(huffheapQueue *heap, hufftree_node *node);
```

#### huff_dequeue
Responsável por desenfileirar a fila. Recebe _heap_, retorna o nó desenfileirado.
```C
//@param heap: priority queue
//@return dequeued node
hufftree_node* huff_dequeue(huffheapQueue *heap);
```

#### huff_get_parent_index
Função auxiliar para a heap, retorna o index do nó pai.
```C
//@param heap: priority queue
//@param i: current index
//@return parent index
int huff_get_parent_index(huffheapQueue *heap, int i);
```

#### huff_get_left_index
Função auxiliar para a heap, retorna o nó a esquerda.
```C
//@param heap: priority queue
//@param i: current index
//@return left index
int huff_get_left_index(huffheapQueue *heap, int i);
```

#### huff_get_right_index
Função auxiliar para a heap, retorna o nó a direita.
```C
//@param heap: priority queue
//@param i: current index
//@return right index
int huff_get_right_index(huffheapQueue *heap, int i);
```

#### min_heapify_huff
Responsável por sempre manter a heap com sua propriedade devida. Recebe _heap_ e _i_.
```C
//@param heap: priority queue
//@param i: current index
void min_heapify_huff(huffheapQueue *heap, int i);
```

#### huff_item_of
Retorna o item do index especificado. Recebe _heap_ e _i_.
```C
//@param heap: priority queue
//@param i: current index
//@return hufftree_node from given index
hufftree_node* huff_item_of(huffheapQueue *heap, int i);
```

#### swap
Responsável por trocar a posição de dois nós.
```C
//swaps huffmantree nodes
void swap(hufftree_node **x, hufftree_node **y);
```

## Huffman

#### get_bytes_frequency
Função responsável por ler a frequência de cada byte no dado arquivo. Recebe _frequency_ e _f_, sendo o ponteiro para uma long long int e o ponteiro para o arquivo em questão, respectivamente.
```C
// @param frequency: long long int array to store bytes frequencies
// @param f: file to count bytes from
void get_bytes_frequency(long long int *frequency, FILE *f);
```

#### compress
Função que encapsula diversos outros processos para a etapa de compactação. Recebe um file stream _input_ e uma string _path_. Comprime o arquivo e concatena a extensão .huff ao _path_.
```C 
//@param input: file to be compressed
//@param path: output path
void *compress(FILE *input, char *path);
```

#### decompress
Função responsável pelo processo de descompactação. Recebe _input_ e _output_, ambos são file stream.
```C
//@param input: file to be decompressed
//@param output: output file stream
void *decompress(FILE *input, FILE *output);
```