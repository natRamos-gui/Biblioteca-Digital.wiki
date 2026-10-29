# TG2 — Modelo de Negócio: Modelagem de Domínio
 
## 1. Sobre este modelo
 
O modelo de domínio abaixo representa os principais conceitos do negócio **Biblioteca Digital** e os relacionamentos entre eles, sem se preocupar com aspectos de implementação (classes do sistema, métodos, etc.) — o foco é descrever o vocabulário e a estrutura do problema.
 
O diagrama foi construído no [draw.io]. Abaixo segue uma prévia do diagrama em Mermaid para visualizar.
 
## 2. Diagrama de domínio (prévia)
 
```mermaid
classDiagram
    class Autor {
        nome: String
        nacionalidade: String
    }
    class Obra {
        titulo: String
        anoPublicacao: Integer
        sinopse: String
        arquivoDigital: Arquivo
    }
    class Categoria {
        nome: String
    }
    class Bibliotecario {
        nome: String
        matricula: String
    }
    class Usuario {
        nome: String
        email: String
        senha: String
    }
    class Comentario {
        texto: String
        data: Date
    }
    class Resumo {
        texto: String
        dataGeracao: Date
    }
    class Questionario {
        dataGeracao: Date
    }
    class Pergunta {
        enunciado: String
        resposta: String
    }
 
    Autor "1" -- "*" Obra : escreve
    Categoria "1" -- "*" Obra : classifica
    Bibliotecario "1" -- "*" Obra : gerencia
    Usuario "*" -- "*" Obra : consulta
    Usuario "*" -- "*" Obra : salva
    Usuario "1" -- "*" Comentario : escreve
    Comentario "*" -- "1" Obra : sobre
    Usuario "1" -- "*" Resumo : solicita
    Resumo "*" -- "1" Obra : de
    Usuario "1" -- "*" Questionario : gera
    Questionario "*" -- "*" Obra : sobre
    Questionario "1" -- "*" Pergunta : contem
```
 
<details>
<summary>📄 Código-fonte do diagrama (draw.io) — </summary>
 
```xml
<mxfile host="app.diagrams.net">
  <diagram name="Modelo de Dominio - Biblioteca Digital" id="domain-model">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1100" pageHeight="850" math="0" shadow="0">
      <root>
        <mxCell id="0" /><mxCell id="1" parent="0" /><mxCell id="autor" value="Autor" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="40" y="40" width="220" height="78" as="geometry" /></mxCell><mxCell id="autor_a0" value="nome: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="autor"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="autor_a1" value="nacionalidade: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="autor"><mxGeometry y="54" width="220" height="24" as="geometry" /></mxCell><mxCell id="obra" value="Obra" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="360" y="40" width="220" height="126" as="geometry" /></mxCell><mxCell id="obra_a0" value="titulo: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="obra"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="obra_a1" value="anoPublicacao: Integer" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="obra"><mxGeometry y="54" width="220" height="24" as="geometry" /></mxCell><mxCell id="obra_a2" value="sinopse: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="obra"><mxGeometry y="78" width="220" height="24" as="geometry" /></mxCell><mxCell id="obra_a3" value="arquivoDigital: Arquivo" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="obra"><mxGeometry y="102" width="220" height="24" as="geometry" /></mxCell><mxCell id="categoria" value="Categoria" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="680" y="40" width="220" height="54" as="geometry" /></mxCell><mxCell id="categoria_a0" value="nome: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="categoria"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="bibliotecario" value="Bibliotecario" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="40" y="300" width="220" height="78" as="geometry" /></mxCell><mxCell id="bibliotecario_a0" value="nome: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="bibliotecario"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="bibliotecario_a1" value="matricula: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="bibliotecario"><mxGeometry y="54" width="220" height="24" as="geometry" /></mxCell><mxCell id="usuario" value="Usuario" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="360" y="300" width="220" height="102" as="geometry" /></mxCell><mxCell id="usuario_a0" value="nome: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="usuario"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="usuario_a1" value="email: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="usuario"><mxGeometry y="54" width="220" height="24" as="geometry" /></mxCell><mxCell id="usuario_a2" value="senha: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="usuario"><mxGeometry y="78" width="220" height="24" as="geometry" /></mxCell><mxCell id="comentario" value="Comentario" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="680" y="300" width="220" height="78" as="geometry" /></mxCell><mxCell id="comentario_a0" value="texto: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="comentario"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="comentario_a1" value="data: Date" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="comentario"><mxGeometry y="54" width="220" height="24" as="geometry" /></mxCell><mxCell id="resumo" value="Resumo" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="40" y="560" width="220" height="78" as="geometry" /></mxCell><mxCell id="resumo_a0" value="texto: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="resumo"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="resumo_a1" value="dataGeracao: Date" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="resumo"><mxGeometry y="54" width="220" height="24" as="geometry" /></mxCell><mxCell id="questionario" value="Questionario" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="360" y="560" width="220" height="54" as="geometry" /></mxCell><mxCell id="questionario_a0" value="dataGeracao: Date" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="questionario"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="pergunta" value="Pergunta" style="swimlane;fontStyle=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParentMax=0;resizeParent=1;collapsible=0;marginBottom=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1"><mxGeometry x="680" y="560" width="220" height="78" as="geometry" /></mxCell><mxCell id="pergunta_a0" value="enunciado: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="pergunta"><mxGeometry y="30" width="220" height="24" as="geometry" /></mxCell><mxCell id="pergunta_a1" value="resposta: String" style="text;align=left;verticalAlign=middle;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;whiteSpace=wrap;html=1;fontSize=11;" vertex="1" parent="pergunta"><mxGeometry y="54" width="220" height="24" as="geometry" /></mxCell><mxCell id="e0" value="1   escreve   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="autor" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e1" value="1   classifica   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="categoria" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e2" value="1   gerencia   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="bibliotecario" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e3" value="*   consulta   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="usuario" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e4" value="*   salva   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="usuario" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e5" value="1   escreve   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="usuario" target="comentario"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e6" value="*   sobre   1" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="comentario" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e7" value="1   solicita   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="usuario" target="resumo"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e8" value="*   de   1" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="resumo" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e9" value="1   gera   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="usuario" target="questionario"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e10" value="*   sobre   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="questionario" target="obra"><mxGeometry relative="1" as="geometry" /></mxCell><mxCell id="e11" value="1   contem   *" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;startArrow=none;fontSize=10;labelBackgroundColor=#ffffff;" edge="1" parent="1" source="questionario" target="pergunta"><mxGeometry relative="1" as="geometry" /></mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```
 
</details>
## 3. Descrição dos conceitos do domínio
 
| Conceito | Descrição |
|---|---|
| **Obra** | Livro ou publicação digitalizada e disponível no acervo da biblioteca. |
| **Autor** | Pessoa responsável pela criação de uma ou mais obras. |
| **Categoria** | Classificação temática usada para organizar as obras (ex.: ficção, técnico, acadêmico). |
| **Bibliotecário** | Responsável por cadastrar, atualizar e remover obras do acervo. |
| **Usuário** | Leitor que consulta, lê, salva, comenta e interage com as obras. |
| **Comentário** | Texto publicado por um usuário a respeito de uma obra. |
| **Resumo** | Resumo de uma obra gerado por IA a pedido de um usuário. |
| **Questionário** | Conjunto de perguntas geradas por IA a partir de uma ou mais obras. |
| **Pergunta** | Item individual de um questionário, com enunciado e resposta. |
 
## 4. Principais relacionamentos
 
- Um **Autor** escreve uma ou várias **Obras** (1 — *).
- Uma **Categoria** classifica várias **Obras** (1 — *).
- Um **Bibliotecário** gerencia várias **Obras** (1 — *).
- Um **Usuário** pode consultar e salvar várias **Obras**, e uma **Obra** pode ser consultada/salva por vários usuários (* — *).
- Um **Usuário** escreve vários **Comentários**; cada **Comentário** é sobre uma única **Obra**.
- Um **Usuário** solicita vários **Resumos**; cada **Resumo** é de uma única **Obra**.
- Um **Usuário** gera vários **Questionários**; um **Questionário** pode abranger uma ou mais **Obras** (* — *), e contém uma ou mais **Perguntas** (1 — *).