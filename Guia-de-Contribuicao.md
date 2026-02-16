# Guia de Contribuição 🤝

Obrigado por querer melhorar o **DevAI Prompts**!

## 🧪 Como Testar um Prompt

Antes de enviar um Pull Request, certifique-se de que o seu prompt funciona.

1.  **Use pelo menos 2 Modelos**:
    *   Teste no **ChatGPT (GPT-4o)**
    *   Teste no **Gemini (1.5 Flash/Pro)**
    *   (Opcional) Teste no **Claude 3.5 Sonnet**

2.  **Verifique a Qualidade**:
    *   A resposta tem alucinações?
    *   A formatação está correta? (Tabelas, blocos de código)
    *   O tom de voz da persona está certo?

## 📝 Padrão de Envio

Ao criar um novo arquivo `.md`, siga este template:

```markdown
# 🤖 [ATUAÇÃO]: [Nome da Persona]

## CONTEXTO
[Descreva o cenário]

## 🎯 OBJETIVOS DA SAÍDA
[Liste o que a IA deve entregar]

## 🚫 RESTRIÇÕES
[Regras do que NÃO fazer]

## 👇 ENTRADA DO USUÁRIO:
{{PLACEHOLDER}}
```

## 🚀 Submetendo

1.  Faça o Fork.
2.  Crie sua branch (`feature/novo-prompt`).
3.  Adicione o arquivo na pasta correta.
4.  Abra o PR com screenshots dos testes.

---

**Dica Pro:** Prompts com exemplos (Few-Shot) têm 3x mais chances de serem aceitos.
