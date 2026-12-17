
# AMD64 architecture diaries - Instruction Encoding #1

## Introdução

Este post será o primeiro de muitos em que apresento um guia para o mundo da arquitetura AMD64. Hoje, irei abordar especificamente sobre o mecanismo de Instruction Encoding utilizado pela AMD64 architecture e descrever todo o comportamento por trás de como o processador consegue decodificar as instruções e determinadas variações especificas que determinadas instruções necessita.

Para começar, é necessário que você tenha um conhecimento básico de arquitetura de computadores e pipelines de CPU. Caso você não tenha essa bagagem, não se preocupe, futuramente irei publicar artigos para cobrir os conhecimentos básicos necessários ou você pode pesquisar por termos qual não conhecem.

Devido ao assunto ter muitas nuânces especificas, recomendo seguir as referências linkadas em cada tópico para um melhor entendimento e absorvição do conteúdo.

## Tabela de conteúdos

- [Introdução](#Introdução)

- [Instruction Encoding](#instructionencoding)

- [Opcode concept and details](#opcodes)

- [ModRM byte specifications and decode](#ModRM)

- [SIB byte specifications and decode](#SIB)

- [Example](#Example)

## Instruction Encoding
Na arquitetura AMD64 as instruções são codificadas como uma string de 1 à 15 bytes de tamanho. E ao contrário do que muitos pensam "48 3B 48 1B" não é um "opcode" para uma instrução. Confesso que no inicio eu chamava isso de "opcode". Na verdade, isso chama-se "Instruction Encoding", o Opcode em si representa apenas 2 nibbles(1byte) qual identifica a operação a ser decodificada e executada pelo CPU.

## Opcode concept and details
O opcode define especificamente a básica operação de uma instrução (add, ret, mov), a correspondência entre o valor binário de um opcode e sua operação é representada em uma tabela chamada Opcode Map, como é indexado por um valor de 8 bits, um opcode map possui 256 entradas. Como a arquitetura possui mais de 256 instruções, múltiplos diferentes opcodes podem ser definidos e a seleção desses Opcode Maps devem ser alternados e codificado na instrução. Encoding Escapes proveêm esse acesso alternado aos Opcode Maps. 

Escape Sequencies ou Encoding Escape podem ter 1, 2 ou 3 bytes de comprimento e deve começar com um byte único específico. // EXTENDER AINDA MAIS

Ref: [Table A-1. Primary Opcode Map (One-byte Opcodes)](https://docs.amd.com/api/khub/documents/BqEoC2FadIAgbrUdEzDJIg/content?Ft-Calling-App=ft%2Fturnkey-portal&Ft-Calling-App-Version=5.4.37#M11.9.84138.Appendix.heading.2.A2.Opcode.Encodings)


## ModRM byte and details
 The file explorer is accessible using the button in left corner of the navigation bar. You can create a new file by clicking the **New file** button in the file explorer. You can also create folders by clicking the **New folder** button.

```
