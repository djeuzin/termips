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

```asm
...
letra_A: .byte 0x18, 0x3C, 0x66, 0x66, 0x7E, 0x7E, 0x66, 0x66
...
```

###### Função main

Na função principal, definimos alguns registradores para contar o número de tentativas e um registrador para alternar entre modo debug e modo normal. O setup segue limpando o display bitmap, gerando um número aleatório que é usado para acessar o banco de palavras e carregar uma palavra a partir do número aleatório. O restante é direto ao ponto: um loop lê até seis entradas do usuário a partir de rotinas com tratamento de erro; com a entrada lida, compara-se com a palavra aleatória e o feedback é apresentado ao usuário no display; por fim se o jogo foi ganho ou perdido, uma mensagem correspondente é apresentada. A seguir apresentamos as principais rotinas utilizadas.

###### Ler entrada

Esse procedimento é um laço infinito que só é encerrado assim que uma palavra de 5 letras minúsculas é inserida pelo usuário.

```asm
.globl LerEntrada
.ent LerEntrada

erro_tamanho:
	# Em caso de erro, a execução
	# volta a essa label e exibe uma mensagem
	# correspondente ao usuário
	...

LerEntrada:
	# Lê entrada e salva no buffer
	...

check_size_a:
	# Verifica se a entrada tem tamanho 5
	# e é composta por caracteres minúsculos
	...

end_check_size_a:
	beq $t1, 5, end_ler_entrada
	j erro_tamanho
	
end_ler_entrada:
	la $v0, buffer_input
	jr $ra

.end LerEntrada
```

###### Registrador para label

Esse procedimento recebe um endereço de um label no registrador `$a0` e um endereço de uma string para ser copiada no registrador `$a1`.

```asm
.globl PalavraParaRotulo
.ent PalavraParaRotulo
PalavraParaRotulo:
	move $t0, $a0
	move $t1, $a1
	li $t3, 0
	
loop_conversion:
	lb $t2, 0($t0)
	sb $t2, 0($t1)
	
	beq $t3, 4, fim_conversion
	
	addi $t0, $t0, 1
	addi $t1, $t1, 1
	addi $t3, $t3, 1
	j loop_conversion
	
fim_conversion:
	# $t0 ta na 5 letra, entao pula pra proxima
	sb $zero, 1($t1)
	jr $ra
	
.end PalavraParaRotulo
```

###### Comparação de palavras

Os procedimentos `CompararPalavras2` e `CondicaoVitoria` são utilizados pela lógica principal do jogo. O primeiro compara a palavra aleatória com o input do usuário e gera uma string auxiliar da forma `XXXXX` onde X pode ser E para letra errada, C para letra C e Q para uma letra na posição errada. A string auxiliar é então usada pelo segundo procedimento para determinar se a condição de vitória (string `CCCCC`) foi atingida. A string auxiliar também é utilizada pra display do feedback.

###### Desenha bitmap

O procedimento DesenhaBitmap é o procedimento principal para o display. Nele é usado manipulação da pilha para chamada de procedimentos auxiliares.

```asm
.globl DesenhaBitmap
.ent DesenhaBitmap
DesenhaBitmap:
	# co ter que chamar outro procedimento dentro, entao pilha
	addi $sp, $sp, -24
	sw $ra, 0($sp)
	sw $s0, 4($sp) # tentativa
	sw $s1, 8($sp) # cores
	sw $s2, 12($sp) # i do loop (0 a 4)
	sw $s3, 16($sp) # espaco da letra atual
	sw $s4, 20($sp) # tentativa atual
	
	move $s0, $a0
	move $s1, $a1
	li $s2, 0
	move $s4, $a2
	
loop_renderiza:
	beq $s2, 5, fim_renderiza
	
	# endereco com base na tentativa
	# EIXO Y
	mul $t0, $s4, 10 # 8 da letra + 2 da margem
	addi $t0, $t0, 2 # margem do lado
	mul $t0, $t0, 256
	
	# EIXO X
	mul $t1, $s2, 10
	addi $t1, $t1, 8
	sll $t1, $t1, 2 # vezes 4 basicamente
	
	li $s3, 0x10040000
	add $s3, $s3, $t0
	add $s3, $s3, $t1
	# $s3 ta no bit certo
	
	
	# letra de cores
	lb $t2, ($s1)
	
	
	lw $a1, color_green # C
	beq $t2, 67, pinta_fundo
	
	lw $a1, color_yellow # Q
	beq $t2, 81, pinta_fundo
	
	lw $a1, color_red # E
	
	
pinta_fundo:
	move $a0, $s3
	jal DesenhaFundoBloco
	
	lb $t3, 0($s0)     # letra de tentativa
	subi $t3, $t3, 97  # -97 para pegar como indice de vetor
	sll $t3, $t3, 2    
	
	la $t4, alfabeto_sprites
	
	# pega a sprite na matriz
	add $t4, $t4, $t3  
	lw $a1, 0($t4)
	
	
	move $a0, $s3
	lw $a2, color_gray
	jal DesenhaLetra
	
	# proxima: letra_tentativa, resultado_comparacao e iteracao
	addi $s0, $s0, 1
	addi $s1, $s1, 1
	addi $s2, $s2, 1
	j loop_renderiza
	
fim_renderiza:
	# pega a pilha de volta
	lw $ra, 0($sp)
	lw $s0, 4($sp)
	lw $s1, 8($sp)
	lw $s2, 12($sp)
	lw $s3, 16($sp)
	lw $s4, 20($sp)
	addi $sp, $sp, 24
	jr $ra			

.end DesenhaBitmap
```

O restante dos procedimentos são procedimentos auxiliares para desenhar no display bitmap. O programa totaliza 740 instruções.

## Testes

### Funcionamento normal

Nesse caso o usuário digita palavras de cinco letras 6 vezes e tenta acertar a palavra aleatória. O programa, como esperado, apresenta o feedback pelo display bitmap e, após 6 tentativas ou menos, apresenta o resultado (vitória ou derrota), conforme as imagens abaixo:

![Demonstração vitória](./assets/vitoria.png)

![Desmonstração derrota](./assets/derrota.png)

![Demonstração jogo](./assets/jogo.png)

### Entradas inválidas

Entradas que não correspondem ao esperado não são aceitas e a execução do programa não é interrompida. A tentativa não é consumida e uma mensagem auxiliar é apresentada:

![Demonstração testes](./assets/testes.png)

## Vídeo

[Link do vídeo](https://youtu.be/dCKBOnJRKt0)

## Integrantes e responsabilidades

- Evandro Keiji Kayano: rotinas de manipulação de strings e display bitmap;
- Filipe Eduardo Dipieri: rotinas para pontuação e ranking e documentação;
- Jaiane Almeida: rotinas para verificar a lógica do jogo;
- Rafael Freire Machado Gonçalves: estruturação da função principal, rotinas de lógica do jogo e documentação;
- Rafael Máximo Barroncas: rotinas de display bitmap.

## Uso de LLMs

Código gerado por LLM foi utilizado para impressão dos desenhos de vitória e derrota. O desenho em bitmap depois de confeccionado pelos autores, foi dimensionado por um modelo de linguagem natural e a função para exibição dos desenhos foi gerada automaticamente.

O restante do código foi feito e criado pelos autores e modelos de linguagem foram utilizados para acelerar o processo de correção e debug.

## Limitações

A principal limitação identificada é a falta de interação direta com o display bitmap. Por conta das limitações de funcionalidade do emulador, não é possível ter uma interação direta e toda a interação é realizada pelo terminal.

Além disso, qualquer cadeia de 5 caracteres minúsculos é aceita. Idealmente apenas palavras válidas devem ser processadas.