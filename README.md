# CompII — Listas de Exercícios de Computação II (Java)

Repositório com as listas de exercícios desenvolvidas em **Java** para a disciplina de **Computação II** (Programação Orientada a Objetos e Interfaces Gráficas — UFRRJ), totalizando 4 listas e 22 exercícios práticos.

## Conteúdo das listas

### Lista 1 — Classes, Objetos e Composição (`Lista1/src/`)
- `exercicio1`: Pedidos e produtos (`Produto`, `ItemPedido`, `Pedido`)
- `exercicio2`: Composição de veículos (`Automovel`, `Motor`, `Roda`)
- `exercicio3`: Associação esportiva (`AssociacaoEsportiva`, `Equipe`, `Jogador`)

### Lista 2 — Encapsulamento, Herança e Polimorfismo (`Lista2/src/`)
- `exercicio1`: Registro de informações (`Info`)
- `exercicio2`: Fatura e itens (`Fatura`, `Item`)
- `exercicio4` e `exercicio5`: Hierarquia de contas (`Conta`, `ContaBancaria`, `ContaCorrente`, `ContaPoupanca`, `ContaCartaoDeCredito`)
- `exercicio7` e `exercicio8`: Cadastro acadêmico e CPF (`Pessoa`, `Aluno`, `Nota`, `Cpf`)
- `exercicio9`: Controle de lotação em transporte (`MicroOnibus`, `Pessoa`)
- `exercicio10`: Geometria com polimorfismo (`Poligono`, `Circulo`, `Quadrado`)

### Lista 3 — Abstração, Padrões e Modelagem Matemática (`Lista3/src/`)
- `exercicio1`: Relação de herança/composição (`Pessoa`, `Filho`)
- `exercicio2`: Modelagem de xadrez (`Xadrez`)
- `exercicio3`: Controle de funcionários (`Funcionario`, `Contador`)
- `exercicio4`: Fábrica de carros (`FabricaCarros`, `Carro`)
- `exercicio5`: Cálculo de comissão e valores monetários (`Funcionario`, `Vendedor`, `Moeda`, `Porcentagem`)
- `exercicio6`: Polígonos simples e compostos (`Poligono`, `Circulo`, `Retangulo`, `Triangulo`, `PoligonosComplexos`)
- `exercicio8`: Funções matemáticas e cálculo de integral (`Funcao`, `Cubica`, `Exponencial`, `FuncaoAgregadora`, `Integral`)

### Lista 4 — Interfaces Gráficas e Eventos (`Lista4/src/`)
- `exercicio1` e `exercicio2`: Interface de teclado com eventos (`Teclado`)
- `exercicio3`: Painel com `Canvas` e eventos de mouse (`PainelComCanvas`)
- `exercicio5`: Interface gráfica (`PainelDois`) integrada ao cálculo de comissão (`Funcionario`, `Vendedor`, `Moeda`, `Porcentagem`)

## Como compilar e executar

Requer **JDK (Java Development Kit)** instalado. Cada exercício possui uma classe principal `Teste.java`:

```bash
# Exemplo: compilar e executar Lista 1 - Exercício 1
cd Lista1
javac -d bin src/exercicio1/*.java
java -cp bin exercicio1.Teste
```

Substitua `Lista1` e `exercicio1` pela lista e pacote desejados.