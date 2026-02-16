# Aprofundamento Técnico 🧠

Entenda o "porquê" das decisões técnicas nos nossos prompts.

---

## 🛡️ Segurança (OWASP Top 10)

Nosso prompt de *Code Review* pede especificamente para verificar vulnerabilidades OWASP. As mais comuns incluem:

1.  **Injection (A03:2021)**: SQL Injection é clássico. Nossos prompts sugerem sempre o uso de *Prepared Statements* ou ORMs seguros.
2.  **Broken Access Control (A01:2021)**: Verificar se o usuário autenticado tem permissão para acessar o recurso.

---

## ⚡ Performance .NET

No prompt de *Performance Review*, focamos em problemas que o compilador não pega, mas que matam a performance em produção:

### 1. `IQueryable` vs `IEnumerable`
O erro mais comum é trazer todos os dados do banco para a memória (`.ToList()`) e depois filtrar (`.Where()`).
*   **Correto:** `db.Users.Where(u => u.Active).ToList()` (Filtra no Banco)
*   **Errado:** `db.Users.ToList().Where(u => u.Active)` (Filtra na Memória)

### 2. `AsNoTracking`
Ao ler dados apenas para exibição, o Entity Framework não precisa rastreá-los. Usar `.AsNoTracking()` economiza memória e CPU significativamente.

---

## 🏗️ SOLID & Clean Code

Nossos prompts de refatoração buscam:
*   **SRP (Single Responsibility Principle)**: Classes e métodos devem fazer apenas uma coisa.
*   **DRY (Don't Repeat Yourself)**: Evitar código duplicado.
*   **KISS (Keep It Simple, Stupid)**: A solução mais simples é geralmente a melhor.
