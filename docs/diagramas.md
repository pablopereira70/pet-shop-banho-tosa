# Diagramas do Sistema

## Casos de Uso (User Cases)

![Casos de Uso - UC01 a UC04](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/pablopereira70/pet-shop-banho-tosa/main/docs/puml/casos-de-uso/usercases_diagram.puml)

```plantuml
@startuml
actor "Atendente" as Atendente

rectangle "Sistema Pet Shop" {
  usecase "UC01 — Autenticar no sistema" as UC01
  usecase "UC02 — Registrar atendimento" as UC02
  usecase "UC03 — Calcular desconto" as UC03
  usecase "UC04 — Emitir resumo do atendimento" as UC04
}

Atendente --> UC01
Atendente --> UC02

UC02 ..> UC03 : <<include>>
UC02 ..> UC04 : <<include>>
@enduml
```

---

## Diagrama de Classes

![Diagrama de Classes](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/pablopereira70/pet-shop-banho-tosa/main/docs/puml/classes/classes_diagram.puml)

```plantuml
@startuml
skinparam classAttributeIconSize 0

class Tutor {
  + nome : String
  + telefone : String
}

class Atendimento {
  + tutor : Tutor
  + animais : Animal[]
  + getSubtotal() : Number
  + calcularDesconto() : Number
  + getDesconto() : Number
  + getTotal() : Number
  + resumo() : Object
}

class Animal {
  + nome : String
  + porte : String
  + servico : Servico
  + getPreco() : Number
}

class Servico {
  + codigo : String
  + nome : String
  + precosPorPorte : Object
  + getPreco(porte : String) : Number
}

Atendimento "1..*" -- "1" Tutor : associado
Atendimento "1..*" o-- "1..*" Animal : agrega
Animal "1..*" -- "1" Servico : relacionado
@enduml
```

---

## Diagramas de Sequência

### SD01 — Autenticar no sistema (Fluxo Principal e Alternativo)

![SD01 - Autenticar](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/pablopereira70/pet-shop-banho-tosa/main/docs/puml/sequencias/SD01.puml)

```plantuml
@startuml
title SD01 — Autenticar no sistema (Fluxo Principal e Alternativo)

actor Atendente
participant "Sistema" as Sistema

Atendente -> Sistema : Informar usuário e senha
Sistema -> Sistema : Validar credenciais

alt Credenciais válidas
  Sistema -> Sistema : Marcar sessão como autenticada
  Sistema --> Atendente : Exibir formulário de atendimento
else Credenciais inválidas
  Sistema --> Atendente : Exibir "Usuário ou senha inválidos"
  Sistema --> Atendente : Manter tela de login
end
@enduml
```

**Fluxo:**
1. Atendente informa usuário e senha
2. Sistema valida as credenciais (admin/1234)
3. **Se válido**: Autentica, salva sessão e mostra tela do app
4. **Se inválido**: Exibe erro e mantém tela de login

---

### SD02 — Registrar atendimento (Fluxo Principal e Alternativo)

![SD02 - Registrar atendimento](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/pablopereira70/pet-shop-banho-tosa/main/docs/puml/sequencias/SD02.puml)

```plantuml
@startuml
title SD02 — Registrar atendimento (Fluxo Principal e Alternativo)

actor Atendente
participant "Sistema" as UI
participant "Tutor" as Tutor
participant "Servico" as Servico
participant "Animal" as Animal
participant "Atendimento" as Atendimento

Atendente -> UI : Informar nome e telefone do tutor
create Tutor
UI -> Tutor : new Tutor(nome, telefone)

loop Para cada animal adicionado
  Atendente -> UI : Informar nome, porte e serviço
  UI -> Servico : getPreco(porte)
  Servico --> UI : preço do porte
  create Animal
  UI -> Animal : new Animal(nome, porte, servico)
  UI -> Animal : get preco()
  Animal --> UI : preço calculado
end

Atendente -> UI : Confirmar registro do atendimento

alt Campo obrigatório vazio
  UI --> Atendente : Bloquear envio (validação de campo obrigatório)
else Campos obrigatórios preenchidos
  create Atendimento
  UI -> Atendimento : new Atendimento(tutor, animais)
  UI --> Atendente : Prosseguir com cálculo e resumo
end
@enduml
```

**Fluxo:**
1. Criação do Tutor (nome e telefone)
2. Loop para cada animal:
   - Seleciona nome, porte e serviço
   - Busca preço pelo porte
   - Cria Animal com preço calculado
3. Validação de campos obrigatórios
4. Criação do Atendimento completo

---

### SD03 — Calcular desconto (Fluxo Principal e Alternativo)

![SD03 - Calcular desconto](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/pablopereira70/pet-shop-banho-tosa/main/docs/puml/sequencias/SD03.puml)

```plantuml
@startuml
title SD03 — Calcular desconto (Fluxo Principal e Alternativo)

participant "Sistema" as UI
participant "Atendimento" as Atendimento

UI -> Atendimento : Informar lista/quantidade de animais

alt Nenhum animal informado (quantidade == 0)
  UI --> UI : Acusar erro e não permitir o cálculo
else Ao menos 1 animal informado (quantidade >= 1)
  Atendimento -> Atendimento : get subtotal()
  Atendimento -> Atendimento : calcularDesconto()
  Atendimento -> Atendimento : get desconto()
  Atendimento -> Atendimento : get total()
  Atendimento --> UI : subtotal, desconto e total recalculados
end
@enduml
```

**Fluxo:**
1. Informa quantidade de animais
2. **Se 0 animais**: Erro, não permite cálculo
3. **Se 1+ animais**:
   - Subtotal = soma dos preços
   - Desconto = 5% (2 pets) ou 10% (3+ pets) ou 0% (1 pet)
   - Total = subtotal - desconto

---

### SD04 — Emitir resumo do atendimento (Fluxo Principal e Alternativo)

![SD04 - Emitir resumo](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/pablopereira70/pet-shop-banho-tosa/main/docs/puml/sequencias/SD04.puml)

```plantuml
@startuml
title UC04 — Emitir resumo do atendimento (Fluxo Principal e Alternativo)

actor Atendente
participant "Sistema" as UI
participant "Atendimento" as Atendimento

Atendente -> UI : Solicitar/visualizar resumo do atendimento

alt Nenhum animal informado
  UI --> Atendente : Bloquear emissão (pré-condição não atendida)
else Ao menos 1 animal informado
  UI -> Atendimento : resumo()
  Atendimento --> UI : { tutor, animais, subtotal, desconto, total }
  UI --> Atendente : Exibir resumo (subtotal, desconto e total em pt-BR)
end
@enduml
```

**Fluxo:**
1. Solicita visualização do resumo
2. **Se não tem animais**: Bloqueia emissão
3. **Se tem 1+ animais**:
   - Retorna: `{ tutor, animais, subtotal, desconto, total }`
   - Exibe formatado em moeda brasileira (R$)

---

## Resumo dos Diagramas

| Diagrama | Objetivo | Principais Classes/Entidades |
|----------|----------|------------------------------|
| Casos de Uso | Mapear funcionalidades | Atendente, UC01-UC04 |
| Classes | Modelar objetos do sistema | Tutor, Animal, Servico, Atendimento |
| SD01 | Autenticação | Atendente, Sistema |
| SD02 | Registro de atendimento | Atendente, UI, Tutor, Animal, Servico, Atendimento |
| SD03 | Cálculo de desconto | UI, Atendimento |
| SD04 | Emissão de resumo | Atendente, UI, Atendimento |