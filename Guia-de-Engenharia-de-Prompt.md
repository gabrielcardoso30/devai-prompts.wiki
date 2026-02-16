# Guia de Engenharia de Prompt 🎓

Este guia destina-se a explicar a filosofia por trás dos prompts do projeto **DevAI Prompts**. Entender como construímos nossos templates permitirá que você os adapte melhor às suas necessidades ou crie os seus próprios.

---

## 🏗️ Anatomia de um Prompt Eficaz

Nós seguimos a estrutura **C.P.T.R.** (Contexto, Persona, Tarefa, Restrição):

### 1. **C**ontexto
*   **O que é**: O cenário onde a IA está inserida.
*   **Exemplo**: *"Você está revisando um código legado de 5 anos atrás escrito em C#."*
*   **Por que importa**: Evita respostas genéricas. A IA precisa saber "onde está".

### 2. **P**ersona
*   **O que é**: O papel que a IA deve assumir.
*   **Exemplo**: *"Atue como um Arquiteto de Software Sênior especializado em Clean Code."*
*   **Por que importa**: Define o tom, a profundidade técnica e o vocabulário da resposta. Um "Senior" responderá diferente de um "Estagiário".

### 3. **T**arefa
*   **O que é**: A instrução direta do que fazer.
*   **Exemplo**: *"Refatore este método para reduzir a complexidade ciclomática."*
*   **Por que importa**: É a ação principal. Deve ser clara e livre de ambiguidades.

### 4. **R**estrição (ou Formato)
*   **O que é**: Limites e regras de saída.
*   **Exemplo**: *"Responda apenas em PT-BR. Não remova a lógica de negócio. Use markdown."*
*   **Por que importa**: Garante que a resposta seja útil e pronta para uso, sem texto introdutório desnecessário ("Claro! Aqui está...").

---

## 🎛️ Dicas de Customização

Ao usar nossos prompts, sinta-se livre para ajustar:

*   **Temperatura (Criatividade)**:
    *   Para *Code Review*: Use baixa (0.2). Queremos precisão.
    *   Para *User Stories*: Use média (0.7). Queremos criatividade nos cenários de teste.
*   **Linguagem**:
    *   Se você trabalha com Java em vez de C#, basta trocar `[C#]` por `[Java]` no prompt. A estrutura se mantém.

---

## 📚 Glossário Rápido

*   **Zero-Shot**: Pedir algo à IA sem dar exemplos.
*   **Few-Shot**: Dar alguns exemplos ("faça como isto...") antes de pedir a tarefa. Nossos prompts usam muito isso.
*   **Chain-of-Thought**: Pedir para a IA "pensar passo a passo" antes de responder, reduzindo alucinações.
