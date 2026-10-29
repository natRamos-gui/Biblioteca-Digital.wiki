# TG3 — Diagrama de Sequência do Sistema (DSS)
 
No Diagrama de Sequência do Sistema (DSS) cada uma elaborou o DSS do caso de uso que especificou no TG1.
 

 
## Carolina Mason — RA: 10771365
 
### DSS — UC01: Incluir Obra
 
```mermaid
sequenceDiagram
    actor Bibliotecario
    participant Sistema as :Sistema
 
    Bibliotecario->>Sistema: selecionarIncluirObra()
    Sistema-->>Bibliotecario: exibirFormularioCadastro()
    Bibliotecario->>Sistema: informarDadosObra(titulo, autor, categoria, ano, sinopse, arquivo)
    Bibliotecario->>Sistema: confirmarCadastro()
    Sistema-->>Bibliotecario: confirmarInclusao()
```
 
### DSS — UC08: Resumir Obra com IA
 
```mermaid
sequenceDiagram
    actor Usuario
    participant Sistema as :Sistema
 
    Usuario->>Sistema: solicitarResumoIA(obra)
    Sistema-->>Usuario: exibirResumo(texto)
```
 
---
 
## Giovanna Cseri — RA: 10771364
 
### DSS — UC02: Atualizar Obra
 
```mermaid
sequenceDiagram
    actor Bibliotecario
    participant Sistema as :Sistema
 
    Bibliotecario->>Sistema: buscarObra(criterio)
    Sistema-->>Bibliotecario: exibirDadosObra(obra)
    Bibliotecario->>Sistema: editarDadosObra(novosDados)
    Bibliotecario->>Sistema: confirmarAtualizacao()
    Sistema-->>Bibliotecario: confirmarAtualizacao()
```
 
### DSS — UC09: Gerar Questionário com IA
 
```mermaid
sequenceDiagram
    actor Usuario
    participant Sistema as :Sistema
 
    Usuario->>Sistema: selecionarObras(obras)
    Usuario->>Sistema: solicitarQuestionarioIA()
    Sistema-->>Usuario: exibirQuestionario(perguntas)
```
 
---
 
## Dhara Pulvirenti — RA: 10780188
 
### DSS — UC03: Remover Obra
 
```mermaid
sequenceDiagram
    actor Bibliotecario
    participant Sistema as :Sistema
 
    Bibliotecario->>Sistema: buscarObra(criterio)
    Sistema-->>Bibliotecario: exibirDadosObra(obra)
    Bibliotecario->>Sistema: confirmarRemocao()
    Sistema-->>Bibliotecario: confirmarRemocao()
```
 
### DSS — UC04: Consultar Obra
 
```mermaid
sequenceDiagram
    actor Usuario
    participant Sistema as :Sistema
 
    Usuario->>Sistema: pesquisarObra(criterios)
    Sistema-->>Usuario: exibirListaObras(obras)
    Usuario->>Sistema: selecionarObra(obra)
    Sistema-->>Usuario: exibirDetalhesObra(obra)
```
 
---
 
## Natália Ramos — RA: 10771391
 
### DSS — UC05: Ler Obra
 
```mermaid
sequenceDiagram
    actor Usuario
    participant Sistema as :Sistema
 
    Usuario->>Sistema: selecionarLerObra(obra)
    Sistema-->>Usuario: exibirConteudoObra(conteudo)
```
 
### DSS — UC06: Salvar Obra
 
```mermaid
sequenceDiagram
    actor Usuario
    participant Sistema as :Sistema
 
    Usuario->>Sistema: selecionarSalvarObra(obra)
    Sistema-->>Usuario: confirmarObraSalva()
```
 
### DSS — UC07: Comentar Obra
 
```mermaid
sequenceDiagram
    actor Usuario
    participant Sistema as :Sistema
 
    Usuario->>Sistema: escreverComentario(texto, obra)
    Usuario->>Sistema: confirmarPublicacao()
    Sistema-->>Usuario: exibirComentarioPublicado(comentario)
```
 