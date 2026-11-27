# Projetos em C

Rascunho de README para `rubensmacielgomes/C_Projetos`.

## Visão geral

Exercícios de C do CS50 e projetos pessoais de automação,
com foco em lógica de programação e sistemas embarcados.

## Conteúdo atual

- `Cs50_2026/`: exercícios `adivinha`, `adivinhacao` e `speller`.
- `Cs50_2026/libcs50-11.0.3/`: biblioteca fornecida pelo CS50.
- `Projetos_C/`: calculadora, aritmética, data e hora e aulas.

## Como compilar

Use GCC com avisos habilitados.

```bash
gcc -Wall -Wextra -o calculadora Projetos_C/calculadora.c
./calculadora
```

Para o projeto `speller`, use o `Makefile` da pasta:

```bash
cd Cs50_2026/speller
make
./speller texts/cat.txt
```

## Pendências

- README original com bloco de código sem fechar e links quebrados.
- Remover binários compilados e pastas `.idea` do repositório.
- A biblioteca `libcs50` tem licença própria: não cubra ela com
  uma licença MIT genérica na raiz.
- Descriptions e topics ainda genéricos.

## Honestidade acadêmica

Projetos do CS50 mantidos para portfólio pessoal.

## Licença

Código autoral: a definir. `libcs50` mantém a licença original.
