# TERMIps

O jogo [Termo](https://term.ooo) implementado em MIPS para o emulador MARS. Funciona como um jogo da forca onde o jogador deve adivinhar uma palavra aleatória de 5 letras em até 6 tentativas. Após cada tentativa o jogador recebe um feedback por meio das cores das letras:


| Letra destacada em vermelho | A letra não está presente na palavra aleatória                    |
| --------------------------- | ----------------------------------------------------------------- |
| Letra destacada em amarelo  | A letra está presente na palavra mas em outra posição             |
| Letra destacada em verde    | A letra está na palavra aleatória e na mesma posição da tentativa |

###### Objetivo

O objetivo principal do projeto é aplicar os conhecimentos desenvolvidos durante o curso de Arquitetura e Organização de Computadores na UNIFESP.

###### Principais funcionalidades

A principal funcionalidade, além da lógica do jogo, é a exibição das tentativas no display bitmap no emulador MARS. Também foi implementada uma função de ranking que salva a pontuação dos jogadores ao final de cada execução. 

###### Integrantes:

- Evandro Keiji Kayano
- Filipe Eduardo Dipieri
- Jaiane Almeida
- Rafael Freire Machado Gonçalves
- Rafael Máximo Barroncas

## Como jogar

Após clonar o repo, execute o emulador no mesmo diretório para que o programa selecione uma palavra aleatória do arquivo `palavras.txt` :

```bash
.../termips $ java -jar <path to mars>/Mars.exe
```

No emulador, abra o arquivo `main.asm`. O próximo passo é configurar o display bitmap. Para isso, selecione a opção "Bitmap Display" no menu Tools (Ferramentas):

![Bitmat Display](./assets/bitmap_display.png)

Em seguida, na nova janela selecione as seguintes opções para que o programa exiba as tentativas corretamente e ajuste o tamanho da janela de display bitmap conforme a imagem abaixo:

| User Width in Pixels     | 8                 |
| ------------------------ | ----------------- |
| Unit Height in Pixels    | 8                 |
| Display Width in Pixels  | 512               |
| Display Height in Pixels | 512               |
| Base address for display | 0x10040000 (heap) |

> [!WARNING]
> Não esqueça de clicar no botão "Conectar ao MIPS" (Connect to MIPS) no canto inferior esquerdo. Se o display não for conectado, os gráficos não serão renderizados.

![Bitmap Display window](./assets/bitmap_display_window.png")

Por fim, compile o programa e execute usando o menu do emulador e ajuste as janelas da maneira que desejar para ter acesso ao terminal e ao display conforme a imagem:

![Recommended display](./assets/recommended_display.png)

No terminal algumas instruções simples são exibidas e um prompt para iniciar as tentativas espera pela entrada do usuário. Agora é só jogar!!

![Test input](./assets/test_input.png)

## Organização do código

##### Diretório

```
.
├── main.asm		# arquivo principal MIPS
├── palavras.txt	# banco de palavras
├── rank.bin		# armazenamento de pontuação
└── README.md
```
##### Código MIPS

O código está dividido em três seções:
1. Dados: strings, mensagens, bitmaps das letras, números e desenhos utilizados
2. Loop principal do jogo: rotinas de setup e laço principal
3. Procedimentos: funções auxiliares

###### Dados

Nesta seção definimos mensagens que são exibidas no terminal e as strings utilizadas:

```asm
.data
...
buffer_banco:      	.space 7000       # buffer para ler o banco de palavras
buffer_input:		.space 100        # buffer para ler entrada do usuário
palavra_escolhida:	.space 6          # string que armazena palavra aleatória
palavra_tentativa:	.space 6          # string que armazena a palavra de entrada
cores_vitoria:		.asciiz "CCCCC"   # string auxiliar para analisar vitória
copia_palavra:		.space 6          # string auxiliar armazena uma copia de uma palavra
cores:			    .space 6          # armazena o resultado da tentativa
...
```

Nesta seção também definimos bitmaps que estão incluídos diretamente no código para letras e desenhos adicionais:

```asim
...
letra_A: .byte 0x18, 0x3C, 0x66, 0x66, 0x7E, 0x7E, 0x66, 0x66
...
```