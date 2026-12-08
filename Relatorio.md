### **LAB GENAI**

### 1. Informações Iniciais:

#### Ferramenta utilizada:
Gemini
#### Data de uso:
01/12
#### Versão utilizada:
Gratuita
#### Link da conversa com a ferramenta:
https://share.gemini.google/lFgITgpqlMSz

### 2. Explicação Conceitual:

Na primeira versão dada, o Gemini me deu um texto resumido com o conceito do Efeito ELIZA, por quem foi desenvolvido, uma explicação de como o programa funciona (usando de exemplo o script DOCTOR) e motivos do efeito ocorrer.
Na segunda versão dada, o Gemini fez uma introdução breve do conceito e por quem foi desenvolvido, fala sobre a arquitetura e a implementação que teve originalmente, demonstrando uma tabela de macnismos de funcionamento, e finalizou explicando como ela é aplicada na atualidade.
A principal diferença entre os dois resultados foi a forma de escrita e demonstração, como também em explicações mais voltadas ao funcionamento.

### 3. Geração de Código:

*"Me faça um programa que receba do usuario idades e que fale ao final qual das idades dadas é a maior"*

```
#include <stdio.h>
int main(void) {
    int quantidade;

    printf("Quantas idades voce deseja informar? ");
    if (scanf("%d", &quantidade) != 1 || quantidade <= 0) {
        printf("Erro: informe um numero inteiro positivo.\n");
        return 1;
    }

    int idade, maior_idade;

    for (int i = 1; i <= quantidade; i++) {
        printf("Digite a %da idade: ", i);
        if (scanf("%d", &idade) != 1 || idade < 0) {
            printf("Erro: idade invalida.\n");
            return 1;
        }

        if (i == 1 || idade > maior_idade) {
            maior_idade = idade;
        }
    }

    printf("\nA maior idade informada foi: %d\n", maior_idade);

    return 0;
}
```

O Gemini criou um programa com tres variaveis inteiras (separadas por etapa, onde uma guarda a quantidade de idades, uma guarda as idades e outra que guarda qual das idades é a maior).
Primeiro, ele usou printf para aparecer a mensagem na tela, pedindo para o usuario digitar a quantidade de idades que será digitada, se a quantidade for diferente de 1 ou menor ou igual a 0, ele avisa na tela para o usuario digitar um numero que seja inteiro e postitivo.
Depois, ele utiliza um for para imprimir o pedido de digitar as idades, se a idade for diferente de 1 ou menor que 0, o programa avisa que o numero digitado não é aceito, e depois usa o if para fazer a condição de se a idade ser igual a 1 ou maior que a variavel da idade maior, então a maior idade será aquela idade.
No final, ele imprime na tela o resultado da idade maior entre as idades dadas.

*"refaça o codigo em linguagem c em nivel iniciante, sem a necessidade de ter que pedir a quantidade de idades, que a primeira mensagem seja "digite as idades" e aultima seja "a maior idade entre as informadas é (maior idade)", e comente todo o rpocesso no codigo e as possiveis vulnerabilidade de segurança dele"*

```
#include <stdio.h> // Biblioteca padrao para entrada (scanf) e saida (printf)

int main(void) {
    int idade;          // Armazena cada idade lida do usuario
    int maior_idade;    // Guarda o maior valor encontrado ate o momento
    int tem_idade = 0;  // Flag (0 = nenhuma idade valida lida ainda, 1 = ja leu pelo menos uma)

    // Mensagem inicial solicitada
    printf("digite as idades\n");
    printf("(digite um numero negativo para encerrar)\n");

    // Vulnerabilidade / risco de entrada:
    // scanf("%d", &idade) espera um inteiro. Se o usuario digitar letras (ex.: "abc"),
    // scanf falha, retorna != 1 e deixa os caracteres no buffer de entrada (stdin).
    // Tambem nao ha limite de quantidade de entradas, o que em uso continuo sem
    // condicao de parada pode gerar negacao de servico (DoS) por consumo de tempo/CPU.
    while (scanf("%d", &idade) == 1) {
        // Valor negativo funciona como sentinela de parada para nao tratar idades impossiveis
        if (idade < 0) {
            break;
        }

        // Vulnerabilidade de validacao de dominio:
        // Idades muito altas (ex.: 999999999) sao aceitas como inteiros validos.
        // Em um sistema real, isso pode causar inconsistencia de dados ou, se houver
        // calculos posteriores com essa variavel, risco de integer overflow (estouro de inteiro).
        if (!tem_idade) {
            // Na primeira idade valida, ela passa a ser a referencia inicial
            maior_idade = idade;
            tem_idade = 1;
        } else if (idade > maior_idade) {
            // Atualiza o maior valor sempre que encontrar uma idade maior
            maior_idade = idade;
        }
    }

    // Verifica se ao menos uma idade valida foi informada antes de imprimir o resultado
    if (tem_idade) {
        // Mensagem final solicitada
        printf("a maior idade entre as informadas é %d\n", maior_idade);
    } else {
        printf("nenhuma idade valida foi informada.\n");
    }

    return 0;
}
```

(1) - As variaveis são todas informadas no ínicio do código, como também no segundo código há a utilização do while, e sinto que a segunda opção se encaixa mais na versão que eu faria um código que pedisse esse enunciado.
(2) - Sim.
(3) - Sim.
(4) - copiei e colei no CodeBlocks e rodei eles.

### 4. Declaração de IA:




