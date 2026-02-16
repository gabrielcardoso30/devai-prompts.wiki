# Galeria de Exemplos 🔍

Veja o impacto real de usar prompts estruturados.

---

## 1. Code Review (Segurança & Clean Code)

### 🔴 Antes (O Código Ruim)
```csharp
public void Processar(string id) {
    var sql = "SELECT * FROM Users WHERE Id = " + id;
    var cmd = new SqlCommand(sql, conn);
    var reader = cmd.ExecuteReader();
    // ... processamento confuso ...
}
```

### 🟢 Depois (Resposta da IA com nosso Prompt)
> **⚠️ Problemas Encontrados**
>
> **🔴 [GRAVIDADE: ALTA] - SQL Injection**
> *   **Onde:** Linha 2 (`var sql = ...`)
> *   **O Problema:** Concatenação direta de strings permite que atacantes manipulem a query.
> *   **A Solução:** Usar parâmetros SQL.
>
> **✅ Versão Refatorada**
> ```csharp
> public async Task ProcessarUsuarioAsync(string id) {
>     var sql = "SELECT * FROM Users WHERE Id = @Id";
>     // ... uso de Parameters.AddWithValue ...
> }
> ```

---

## 2. Especificação de Tarefas (PM)

### 🔴 Antes (O Pedido Vago)
*"Preciso de uma tela de login pro app."*

### 🟢 Depois (Resposta da IA com nosso Prompt)
> **### 🏷️ [FEAT] Implementar Tela de Login (Autenticação)**
>
> **📖 História do Usuário**
> "Como **usuário do aplicativo**, eu quero **inserir minhas credenciais**, para que **eu possa acessar minha conta com segurança**."
>
> **✅ Critérios de Aceite**
> 1.  O sistema deve validar e-mail e senha.
> 2.  O botão "Entrar" deve ficar desabilitado enquanto os campos estiverem vazios.
> 3.  **Caso de Erro:** Se a senha estiver incorreta, exibir "Credenciais inválidas" (não revelar se é e-mail ou senha).
>
> **🛠️ Checklist Técnico**
> - [ ] Criar endpoint `POST /api/auth/login`
> - [ ] Criar layout da tela (Mobile First)
> - [ ] Implementar validação de input
