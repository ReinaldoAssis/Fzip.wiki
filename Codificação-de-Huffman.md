# Codificação de Huffman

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