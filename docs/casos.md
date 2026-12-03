# Casos de uso — aplicação de exemplo (Pet Shop)




## Casos de uso

### UC01 — Autenticar no sistema

- **Ator:** Atendente
- **Pré-condição:** nenhuma
- **Fluxo principal:**
  1. O atendente informa usuário e senha.
  2. O sistema valida as credenciais.
  3. O sistema exibe o formulário de atendimento.
- **Fluxo alternativo:** 
1. credenciais inválidas → o sistema exibe *"Usuário ou senha
  inválidos"* e mantém a tela de login.
- **Pós-condição:** sessão marcada como autenticada em `sessionStorage`.

### UC02 — Registrar atendimento

- **Ator:** Atendente
- **Pré-condição:** atendente autenticado
- **Fluxo principal:**
  1. O atendente informa o nome e o telefone do tutor.
  2. Adiciona um ou mais animais, informando nome, porte e serviço.
  3. O sistema **inclui** o caso de uso **UC03 (Calcular valor)** para calcular o preço de cada animal conforme o porte.
  4. O atendente confirma o registro.
  5. O sistema **inclui** o caso de uso **UC04 (Emitir resumo)** para exibir o resumo com subtotal, desconto e total.
- **Fluxo alternativo:** 
  1. campo obrigatório vazio → o navegador bloqueia o envio.

### UC03 — Calcular desconto

- **Ator:** Nenhum (<<include>> UC02)
- **pré condições :**

  O sistema deve atender as seguintes regras de desconto em relação a quantidade de animais:

  - Caso seja atendido só um animal por cliente não será aplicado desconto
  - Caso sejam atendidas 2 animais por cliente será aplicado 5% de desconto
  - Caso sejam atendidos 3 animais ou mais por cliente será aplicado 10% de desconto


- Fluxo principal:
  1. Sistema recebe a quantidade de animais por cliente
  2. Calcula o desconto com base na quantidade
  3. Retorna o valor final

- Fluxo alternativo:
  1. Não é informado nenhum animal- Sistema acusa erro e nao permite o cálculo

- **Pós-condição:** o desconto e o total são recalculados a cada alteração na
  tabela de animais.

### UC04 — Emitir resumo do atendimento


- **Ator:** Nenhum (<<include>> UC02)
- **Pré-condição:** ao menos um animal informado
- **Fluxo principal:**
  1. Atendente preenche as informações sobre o atendimento
  2. Sistema exibe subtotal, desconto e total em reais editáveis pel.
  3. Atendente solicita ao sistema a emissão do resumo de atendimento

  

