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