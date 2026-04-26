# 🚀 Notação Big O

## 🧠 Entendimento

- Big O é o nome dado à **complexidade de um algoritmo** quanto ao seu desempenho.
- Está diretamente ligado tanto ao **tempo de execução** quanto aos **recursos de processamento e memória**.
- O seu principal objetivo é mostrar **quanto o aumento de dados** pode impactar o tempo de processamento, dependendo de como ele está sendo tratado.

## 🎯 Explicação para um interlocutor

De forma mais simples, podemos dizer que esse estudo avalia **em quanto tempo e quanto esforço** (seja do seu cérebro ou do cérebro da sua máquina) é necessário para resolver um problema que envolve muitos dados.

Você é um **maquinista de trens** com diversas quantidades de vagões e precisa encontrar passageiros que sempre ficam com **som alto** dentro do trem.

| Complexidade        | Metáfora do Trem                                                                 | Explicação Simples                                                                 |
|--------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **O(1) – Tempo constante**  | O passageiro problemático sempre senta no **primeiro banco do primeiro vagão**. | ⏱️ Não importa quantos vagões o trem tenha, você sempre encontra o passageiro no mesmo tempo. |
| **O(log n) – Tempo logarítmico** | Você tem um **detector de som que permite eliminar metade dos vagões** a cada verificação. | 🔍 Cada inspeção corta pela metade o número de vagões a checar, então você encontra o passageiro muito mais rápido que indo vagão por vagão. |
| **O(n) – Tempo linear**     | O passageiro **muda de lugar constantemente**.                                 | 🚶 Você precisa percorrer todos os vagões até encontrá-lo; o tempo cresce proporcionalmente ao tamanho do trem. |
| **O(n²) – Tempo quadrático**| Todos os passageiros estão com som alto e você precisa **ordenar do menor para o maior som** para aplicar multas proporcionais. | ⚠️ Você compara cada passageiro com todos os outros; o número de comparações cresce muito rápido à medida que o trem fica maior. |

## 📌 Exemplos do dia a dia

A partir desse estudo, pude enxergar situações do meu dia a dia onde esse conceito é colocado em prática.  
Além disso, ele me fez refletir sobre vários **pontos de melhoria** que podem ser implementados.

### 💡 Situações:

> O cliente tem uma lista de benefícios disponíveis no CPF dele (MARGEM LIVRE, PORTABILIDADE, CARTÃO, etc.).  
> Nosso sistema possui um parametrizador que contém filtros para cada benefício.  
> Esses filtros analisam atributos específicos para cada benefício, como **ativação de seguro, versão mínima apresentável**, etc.  
> O BFF itera os benefícios disponíveis e também a lista de benefícios do parametrizador para retornar apenas os permitidos.  
> Exemplo prático de **O(n²)**.