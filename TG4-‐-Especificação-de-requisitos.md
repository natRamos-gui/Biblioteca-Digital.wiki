# Especificação de Requisitos de Software

## Histórico de Revisões

| Versão | Data | Descrição | Autor |
| --- | --- | --- | --- |
| 1.0 | 12/11/2026 | Primeira versão da especificação de requisitos do sistema Biblioteca Digital. | Grupo Super |

---

## 1. Introdução

### 1.1 Propósito e escopo do produto

A Biblioteca Digital é um sistema web para gerenciar e disponibilizar obras digitalizadas. Bibliotecários incluem (digitalizam), atualizam, removem e consultam obras. Usuários consultam, leem e salvam obras, escrevem comentários e usam inteligência artificial (IA) para resumir obras e gerar questionários de estudo.

O objetivo é facilitar o acesso ao acervo e apoiar o estudo, com uma ferramenta simples, segura e com as informações sempre disponíveis. Esses três pontos (simplicidade, segurança e disponibilidade das informações) são os critérios de qualidade prioritários do projeto. Para a instituição que a utiliza, a biblioteca digital amplia o alcance do acervo e reduz o trabalho manual de catalogação e consulta.

---

## 2. Descrição Geral

### 2.1 Perspectiva do produto

Produto novo e personalizado, desenvolvido como projeto acadêmico. Não faz parte de um pacote de produtos nem é um produto de prateleira. Funciona de forma independente, usando um serviço externo de IA para resumos e questionários.

### 2.2 Funções do produto

- Incluir (digitalizar) obras no acervo.
- Atualizar os dados de uma obra.
- Remover obras do acervo.
- Consultar obras.
- Ler obras online.
- Salvar obras na lista pessoal do usuário.
- Comentar obras.
- Resumir obras usando IA.
- Gerar questionários sobre uma obra usando IA.

### 2.3 Usuários e características de uso

| Tipo de usuário | Objetivos | Regras de utilização |
| --- | --- | --- |
| Bibliotecário | Manter o acervo: incluir, atualizar, remover e consultar obras. | Precisa estar autenticado. Tem acesso às funções de gerenciamento do acervo, que o usuário comum não tem. |
| Usuário (leitor) | Consultar, ler e salvar obras; comentar; gerar resumos e questionários com IA. | Precisa estar autenticado para salvar, comentar e usar a IA. Não altera o acervo. |

Hierarquia: o bibliotecário tem permissões maiores que o usuário, pois gerencia o acervo que o usuário consome.

### 2.4 Ambiente operacional

Aplicação web, acessada por navegadores atuais (Chrome, Firefox, Edge e Safari, em versões recentes), em computadores e celulares. O sistema roda em um servidor com acesso à internet e a um banco de dados. Não é exigido hardware específico do usuário além de um dispositivo com navegador.

---

## 3. Requisitos de interface externa

### 3.1 Interface de usuário

Interface web simples e de fácil navegação, com o mesmo padrão visual em todas as telas. Telas principais: login, busca e listagem de obras, leitura da obra, lista de obras salvas, comentários, resumo e questionário gerados por IA e, para o bibliotecário, o cadastro e a edição de obras. O layout deve se adaptar a telas de computador e celular. O detalhamento das telas será feito em documento próprio.

### 3.2 Interface de hardware

O sistema não exige hardware especial do usuário final. A digitalização das obras é feita pelo bibliotecário com scanner ou equipamento equivalente, e o sistema recebe o arquivo digital gerado (por exemplo, PDF ou imagem).

### 3.3 Interface de software

O sistema se comunica com: um banco de dados, que guarda obras, usuários, obras salvas e comentários; um serviço externo de IA, acessado por API, para gerar resumos e questionários; e um serviço de autenticação de usuários.

### 3.4 Interface de comunicação

A comunicação entre o navegador e o servidor, e entre o servidor e a API de IA, é feita por HTTPS. Se for adotado o envio de e-mails (por exemplo, para recuperação de senha), eles serão enviados por um serviço de e-mail do servidor.

---

## 4. Recursos do sistema

### 4.1 Recurso 1 – Gerenciar obras (incluir, atualizar e remover)

#### 4.1.1 Descrição e prioridade

Permite ao bibliotecário incluir obras digitalizadas, atualizar seus dados e removê-las do acervo. Prioridade: alta, pois sem obras o sistema não tem utilidade.

#### 4.1.2 Sequência de Estímulo/Resposta

1. O bibliotecário faz login e escolhe "Incluir obra".
2. O sistema exibe o formulário de cadastro.
3. O bibliotecário preenche os dados e envia o arquivo digitalizado.
4. O sistema valida, grava a obra e confirma o cadastro.
5. Para atualizar ou remover, o bibliotecário seleciona a obra e escolhe a ação. O sistema pede confirmação antes de remover.

#### 4.1.3 Requisitos funcionais

- **REQ-1:** O sistema deve permitir que o bibliotecário inclua uma obra com título, autor e arquivo digital.
- **REQ-2:** O sistema deve validar os campos obrigatórios e o formato do arquivo antes de gravar a obra.
- **REQ-3:** O sistema deve permitir que o bibliotecário atualize os dados de uma obra.
- **REQ-4:** O sistema deve permitir que o bibliotecário remova uma obra, após confirmação.
- **REQ-5:** O sistema deve permitir essas ações somente a usuários com perfil de bibliotecário.

### 4.2 Recurso 2 – Consultar obras

#### 4.2.1 Descrição e prioridade

Permite buscar e visualizar as obras do acervo. Prioridade: alta, pois é a porta de entrada para as demais funções do usuário.

#### 4.2.2 Sequência de Estímulo/Resposta

1. O usuário informa um termo de busca.
2. O sistema lista as obras correspondentes.
3. O usuário seleciona uma obra e o sistema mostra seus detalhes.

#### 4.2.3 Requisitos funcionais

- **REQ-6:** O sistema deve permitir buscar obras por título e autor.
- **REQ-7:** O sistema deve exibir a lista de resultados com os dados principais de cada obra.
- **REQ-8:** O sistema deve exibir a mensagem "nenhuma obra encontrada" quando a busca não tiver resultados.

### 4.3 Recurso 3 – Ler obra

#### 4.3.1 Descrição e prioridade

Permite ler o conteúdo digital da obra no próprio sistema. Prioridade: alta.

#### 4.3.2 Sequência de Estímulo/Resposta

1. O usuário seleciona "Ler" em uma obra.
2. O sistema carrega e exibe o conteúdo da obra.

#### 4.3.3 Requisitos funcionais

- **REQ-9:** O sistema deve exibir o conteúdo da obra no navegador.
- **REQ-10:** O sistema deve permitir navegar entre as páginas da obra.

### 4.4 Recurso 4 – Salvar obras

#### 4.4.1 Descrição e prioridade

Permite ao usuário guardar obras em uma lista pessoal para acesso rápido. Prioridade: média.

#### 4.4.2 Sequência de Estímulo/Resposta

1. O usuário escolhe "Salvar" em uma obra.
2. O sistema adiciona a obra à lista do usuário e confirma.
3. O usuário pode abrir a lista e remover obras dela.

#### 4.4.3 Requisitos funcionais

- **REQ-11:** O sistema deve permitir que o usuário salve uma obra em sua lista pessoal.
- **REQ-12:** O sistema deve permitir que o usuário visualize e remova obras salvas.
- **REQ-13:** O sistema deve garantir que cada lista seja visível apenas ao seu dono.

### 4.5 Recurso 5 – Comentar obras

#### 4.5.1 Descrição e prioridade

Permite ao usuário registrar comentários sobre uma obra. Prioridade: baixa.

#### 4.5.2 Sequência de Estímulo/Resposta

1. O usuário escreve um comentário na página da obra e envia.
2. O sistema grava o comentário e o exibe junto da obra.

#### 4.5.3 Requisitos funcionais

- **REQ-14:** O sistema deve permitir que usuários autenticados comentem uma obra.
- **REQ-15:** O sistema deve exibir os comentários da obra com o nome do autor e a data.
- **REQ-16:** O sistema deve permitir que o usuário exclua os próprios comentários.

### 4.6 Recurso 6 – Resumir obra com IA

#### 4.6.1 Descrição e prioridade

Gera um resumo da obra usando IA, para o usuário ter uma visão rápida do conteúdo. Prioridade: média. Risco: depende de um serviço externo e o resultado pode conter erros.

#### 4.6.2 Sequência de Estímulo/Resposta

1. O usuário escolhe "Resumir com IA" em uma obra.
2. O sistema envia o conteúdo ao serviço de IA.
3. O sistema exibe o resumo gerado ou, em caso de falha, uma mensagem de erro.

#### 4.6.3 Requisitos funcionais

- **REQ-17:** O sistema deve gerar um resumo da obra selecionada usando IA.
- **REQ-18:** O sistema deve informar ao usuário que o resumo foi gerado por IA.
- **REQ-19:** O sistema deve exibir uma mensagem de erro clara se o serviço de IA estiver indisponível.

### 4.7 Recurso 7 – Gerar questionário com IA

#### 4.7.1 Descrição e prioridade

Gera um questionário sobre a obra usando IA, para apoiar o estudo. Prioridade: média. Risco: depende de um serviço externo.

#### 4.7.2 Sequência de Estímulo/Resposta

1. O usuário escolhe "Gerar questionário" em uma obra.
2. O sistema envia o conteúdo ao serviço de IA.
3. O sistema exibe as perguntas geradas.

#### 4.7.3 Requisitos funcionais

- **REQ-20:** O sistema deve gerar um questionário com perguntas sobre a obra selecionada usando IA.
- **REQ-21:** O sistema deve informar ao usuário que o questionário foi gerado por IA.
- **REQ-22:** O sistema deve exibir uma mensagem de erro clara se o serviço de IA estiver indisponível.

---

## 5. Requisitos não-funcionais

- **RNF-1 (Usabilidade/simplicidade):** o usuário deve conseguir encontrar e abrir uma obra em poucos passos, sem treinamento prévio.
- **RNF-2 (Segurança):** o acesso deve exigir autenticação, com senhas armazenadas de forma criptografada e comunicação via HTTPS.
- **RNF-3 (Segurança):** as funções de gerenciamento do acervo devem ser restritas ao perfil de bibliotecário.
- **RNF-4 (Disponibilidade):** o acervo deve estar disponível para consulta e leitura de forma contínua, com o mínimo de interrupções.
- **RNF-5 (Confiabilidade):** os dados do acervo devem passar por cópias de segurança periódicas.
- **RNF-6 (Desempenho):** buscas e abertura de obras devem responder em poucos segundos em condições normais de uso.
- **RNF-7 (Compatibilidade):** o sistema deve funcionar nos principais navegadores atuais, em computadores e celulares.
- **RNF-8 (Suporte):** falhas do serviço de IA não devem impedir o uso das demais funções.

---

## 6. Modelos de análise

### 6.1 Diagrama de casos de uso

```plantuml
@startuml
left to right direction
actor "Bibliotecário" as B
actor "Usuário" as U

rectangle "Biblioteca Digital" {
  usecase "Incluir obra" as UC1
  usecase "Atualizar obra" as UC2
  usecase "Remover obra" as UC3
  usecase "Consultar obras" as UC4
  usecase "Ler obra" as UC5
  usecase "Salvar obra" as UC6
  usecase "Comentar obra" as UC7
  usecase "Resumir obra com IA" as UC8
  usecase "Gerar questionário com IA" as UC9
}

B --> UC1
B --> UC2
B --> UC3
B --> UC4
U --> UC4
U --> UC5
U --> UC6
U --> UC7
U --> UC8
U --> UC9
@enduml
```

### 6.2 Diagrama de classes

```plantuml
@startuml
skinparam classAttributeIconSize 0

abstract class Usuario {
  -id: int
  -nome: String
  -email: String
  -senhaHash: String
  +autenticar(email, senha): boolean
}

class Bibliotecario {
  +incluirObra(dados, arquivo): Obra
  +atualizarObra(idObra, dados): void
  +removerObra(idObra): void
  +consultarObras(termo): Obra
}

class Leitor {
  +consultarObras(termo): Obra
  +lerObra(idObra): void
  +salvarObra(idObra): void
  +comentarObra(idObra, texto): Comentario
  +resumirObra(idObra): Resumo
  +gerarQuestionario(idObra): Questionario
}

class Obra {
  -id: int
  -titulo: String
  -autor: String
  -arquivoDigital: String
  -dataInclusao: Date
  +atualizarDados(dados): void
  +obterConteudo(): String
}

class ObraSalva {
  -id: int
  -dataSalvamento: Date
}

class Comentario {
  -id: int
  -texto: String
  -data: Date
}

class Resumo {
  -id: int
  -texto: String
  -dataGeracao: Date
}

class Questionario {
  -id: int
  -dataGeracao: Date
}

class Pergunta {
  -enunciado: String
  -alternativas: String
  -respostaCorreta: String
}

class ServicoIA <<externo>> {
  +gerarResumo(conteudo): String
  +gerarPerguntas(conteudo): Pergunta
}

Usuario <|-- Bibliotecario
Usuario <|-- Leitor
Bibliotecario "1" --> "0..*" Obra : gerencia
Leitor "1" --> "0..*" ObraSalva : possui
ObraSalva "0..*" --> "1" Obra : refere-se a
Leitor "1" --> "0..*" Comentario : escreve
Comentario "0..*" --> "1" Obra : sobre
Obra "1" --> "0..*" Resumo : tem
Obra "1" --> "0..*" Questionario : tem
Questionario "1" *-- "1..*" Pergunta : contém
Leitor ..> ServicoIA : usa
@enduml
```

### 6.3 Diagramas de sequência

#### 6.3.1 Incluir obra

```plantuml
@startuml
actor "Bibliotecário" as B
participant "Tela de Cadastro" as T
participant "Sistema" as S
participant "Banco de Dados" as BD

B -> T : Escolhe "Incluir obra"
T --> B : Exibe formulário
B -> T : Preenche dados e envia arquivo
T -> S : incluirObra(dados, arquivo)
S -> BD : Valida e grava a obra
alt dados válidos
  BD --> S : Confirmação
  S --> T : Obra cadastrada
  T --> B : Exibe confirmação
else dados inválidos
  S --> T : Erro de validação
  T --> B : Exibe mensagem de erro
end
@enduml
```

#### 6.3.2 Consultar e ler obra

```plantuml
@startuml
actor "Usuário" as U
participant "Tela de Busca" as T
participant "Sistema" as S
participant "Banco de Dados" as BD

U -> T : Informa termo de busca
T -> S : consultarObras(termo)
S -> BD : Busca por título e autor
BD --> S : Lista de obras
alt há resultados
  S --> T : Lista de obras
  T --> U : Exibe resultados
  U -> T : Seleciona "Ler"
  T -> S : lerObra(idObra)
  S -> BD : Busca conteúdo da obra
  BD --> S : Arquivo digital
  S --> T : Conteúdo da obra
  T --> U : Exibe a obra
else sem resultados
  S --> T : Nenhuma obra encontrada
  T --> U : Exibe mensagem
end
@enduml
```

#### 6.3.3 Resumir obra com IA

```plantuml
@startuml
actor "Usuário" as U
participant "Tela da Obra" as T
participant "Sistema" as S
participant "Banco de Dados" as BD
participant "Serviço de IA" as IA

U -> T : Escolhe "Resumir com IA"
T -> S : resumirObra(idObra)
S -> BD : Busca conteúdo
BD --> S : Conteúdo
S -> IA : gerarResumo(conteudo)
alt IA disponível
  IA --> S : Texto do resumo
  S -> BD : Grava resumo
  S --> T : Resumo gerado por IA
  T --> U : Exibe o resumo
else IA indisponível
  IA --> S : Erro
  S --> T : Falha ao gerar resumo
  T --> U : Exibe mensagem de erro
end
@enduml
```

O fluxo de gerar questionário com IA segue o mesmo desenho do resumo, trocando `resumirObra` por `gerarQuestionario` e `gerarResumo` por `gerarPerguntas`.

### 6.4 Especificações de caso de uso

As especificações detalhadas de cada caso de uso (uma por integrante do grupo) estão na página da Wiki dedicada aos casos de uso.