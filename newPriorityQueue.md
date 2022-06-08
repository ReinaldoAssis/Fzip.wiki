Função responsável por criar uma fila de prioridades. Não recebe nenhum argumento. Retorna uma fila onde o primeiro elemento é nulo.
`priorityQueue *newPriorityQueue()
{
    priorityQueue *fila = (priorityQueue *) malloc(sizeof(priorityQueue));
    fila->head = NULL;
    return fila;
}`