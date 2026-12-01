# 🐍 Análise de Código e Tratamento de Falhas em Python — Cadastro de Freelancers

Estudo técnico desenvolvido na disciplina de **Linguagem de Programação** (CST em Segurança Cibernética — UniCesumar), analisando o comportamento, limites e pontos de falha de uma aplicação em Python para cadastro e consulta de freelancers (`código`, `nome`, `e-mail`, `linguagem` e `valor/hora`).

---

## 🎯 Objetivo da Análise

Avaliar como o código se comporta diante de inconsistências de chaves, ausência de limites operacionais, entradas inválidas do usuário e gerenciamento de identificadores sequenciais — competências essenciais para escrever código mais previsível e seguro.

---

## 🔍 Pontos Analisados

### 1. Acesso a Chave Inexistente em Dicionário (`freelancer["preco"]` vs. `freelancer["valor"]`)
* **Comportamento:** O programa encerra em tempo de execução com `KeyError`, pois os dicionários são armazenados com a chave `"valor"` e não `"preco"`.
* **Impacto:** Falha abrupta na exibição dos registros ao chamar a função `imprime()`.

### 2. Controle de Capacidade da Lista (`if len(lista) < 5:`)
* **Comportamento:** Remover a verificação elimina o limite de 5 cadastros previsto na aplicação, permitindo inserções contínuas e impedindo que a mensagem `"Lista de freelancers lotada!"` seja disparada.
* **Impacto:** Perda da restrição de capacidade definida para o fluxo.

### 3. Entrada Não Numérica no Menu (`op = int(input())`)
* **Comportamento:** Se o usuário digitar um valor não numérico, `int()` lança exceção e interrompe a execução do programa.
* **Melhoria de robustez:** Ler a entrada como string (`input()`) sem conversão direta para `int()` e comparar as opções como texto (entre aspas), direcionando entradas fora do esperado para o fluxo de `"Erro: opção inválida!"`.

### 4. Incremento do Identificador (`cont += 1`)
* **Comportamento:** Incrementa o contador a cada novo cadastro dentro do laço `while` a partir de `cont = 0`.
* **Impacto da remoção:** Sem `cont += 1`, todos os cadastros recebem o código `0`, quebrando a unicidade sequencial esperada para o campo `"cod"`.

---

## 🛠️ Tecnologias e Conceitos
* **Linguagem:** Python 3
* **Estruturas e conceitos:** `list`, `dict`, funções (`def`), laços (`while`, `for`), condicionais (`if`/`elif`/`else`), validação de entrada e integridade de identificadores.

## 📚 Referência
OLIVEIRA, Pietro Martins. *Linguagem de Programação*. Maringá – PR: UniCesumar, 2023.
