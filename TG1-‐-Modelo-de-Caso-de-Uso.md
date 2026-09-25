# TG1 — Modelo de Caso de Uso: Biblioteca Digital

**Disciplina:** ENGENHARIA DE SOFTWARE — **Turma:** 02H

**Integrantes:**

| Nome | RA | Caso de uso especificado |
|---|---|---|
| Carolina Mason | 10771365 | UC03 — Incluir obra |
| Dhara Dantas | 10780188 | UC06 — Consultar obras |
| Giovanna Cseri | 10771364 | UC09 — Comentar obra |
| Natalia Ramos | 10771391 | UC10 — Resumir obra com IA |

---

## 1. Visão geral

O grupo modelou a **Biblioteca Digital** como um sistema que resolve dois problemas ao mesmo tempo: dar aos bibliotecários uma forma organizada de manter o acervo digitalizado e dar aos leitores um jeito simples de acessar esse acervo de qualquer lugar. Do lado da gestão, o bibliotecário inclui, atualiza, remove e consulta obras. Do lado do leitor, além de consultar e ler as obras, é possível salvá-las, comentar, gerar resumos e montar questionários com apoio de inteligência artificial.

Para chegar nesse recorte, discutimos qual seria o "núcleo" do sistema e o que ficaria como funcionalidade adicional. Decidimos manter a busca e a leitura como funções centrais — sem elas o sistema perde o sentido — e tratar os recursos de IA (resumo e questionário) como funcionalidades que enriquecem a experiência, mas que não podem comprometer o funcionamento básico caso fiquem indisponíveis.

## 2. Atores

| Ator | Tipo | Descrição |
|---|---|---|
| **Leitor** | Primário | Estudante, pesquisador ou qualquer pessoa interessada em consultar e consumir o conteúdo do acervo. |
| **Bibliotecário** | Primário | Quem mantém o acervo: inclui obras digitalizadas, atualiza registros, remove itens e também consulta. |
| **Serviço de IA** | Secundário (sistema externo) | Componente externo responsável por gerar resumos e questionários a partir do conteúdo das obras. |

## 3. Diagrama de caso de uso
<img width="2400" height="1950" alt="diagrama-casos-de-uso" src="https://github.com/user-attachments/assets/93fe1407-9586-443e-8a3a-754b76226b50" />

**Como ler o diagrama:**
- Os bonecos representam os **atores**; as elipses são os **casos de uso**; o retângulo delimita a **fronteira do sistema**.
- As linhas contínuas indicam quais atores participam de qual caso de uso.
- As linhas tracejadas com `«include»` indicam que aquele caso de uso sempre passa pela autenticação antes de ser executado.
- A linha tracejada com `«extend»` indica que resumir uma obra (UC10) é algo que pode acontecer durante a leitura (UC07), mas não é obrigatório.

## 4. Catálogo de casos de uso

| ID | Caso de uso | Ator(es) | Descrição resumida | Especificado por |
|---|---|---|---|---|
| UC01 | Cadastrar-se | Leitor | O leitor cria sua conta no sistema. | — |
| UC02 | Autenticar-se | Leitor, Bibliotecário | Valida usuário e senha e abre a sessão de acordo com o perfil. | — |
| UC03 | Incluir obra | Bibliotecário | Cadastro de uma nova obra, com metadados e arquivo digitalizado. | **Carolina** |
| UC04 | Atualizar obra | Bibliotecário | Edição dos dados e/ou substituição do arquivo de uma obra já cadastrada. | — |
| UC05 | Remover obra | Bibliotecário | Exclusão de uma obra do acervo. | — |
| UC06 | Consultar obras | Leitor, Bibliotecário | Busca, filtro e visualização dos detalhes das obras. | **Dhara** |
| UC07 | Ler obra | Leitor | Leitura da obra diretamente no navegador. | — |
| UC08 | Salvar obra na estante | Leitor | O leitor guarda obras numa lista pessoal. | — |
| UC09 | Comentar obra | Leitor | Inclusão, edição e remoção de comentários numa obra. | **Giovanna** |
| UC10 | Resumir obra com IA | Leitor, Serviço de IA | Geração de um resumo da obra com apoio de IA. | **Natalia** |
| UC11 | Gerar questionário com IA | Leitor, Serviço de IA | Geração de um questionário a partir de uma ou mais obras. | — |

**Sobre os relacionamentos entre casos de uso:**

Optamos por extrair a autenticação (UC02) como um caso de uso à parte, incluído por todos os outros que exigem login — UC03, UC04, UC05, UC08, UC09, UC10 e UC11 — em vez de repetir essa verificação dentro de cada um. Já o UC10 foi modelado como extensão de UC07 porque entendemos que resumir com IA é uma ação que só faz sentido a partir do momento em que o leitor já está olhando para a obra (seja na tela de detalhes, seja durante a leitura), mas que o leitor pode simplesmente nunca usar.

## 5. Premissas adotadas pelo grupo

O enunciado não detalha alguns pontos do sistema, então o grupo teve que tomar algumas decisões para conseguir avançar na modelagem. Essas decisões estão listadas abaixo e, num projeto real, seriam confirmadas com o cliente antes de seguir para as próximas etapas.

1. Consultar (UC06) e ler (UC07) obras não exige login — qualquer visitante pode fazer isso. Já salvar na estante, comentar e usar os recursos de IA exigem que o leitor esteja autenticado.
2. As contas de bibliotecário são criadas previamente (por exemplo, por um administrador). O autocadastro (UC01) vale só para leitores.
3. O sistema aceita obras digitalizadas em PDF e EPUB.
4. Todo o acervo é composto por obras de domínio público ou com autorização de distribuição — não tratamos, nesta etapa, de obras protegidas sem essa autorização.
5. Presumimos que pode existir algum limite de uso dos recursos de IA por usuário, já que cada chamada tem custo.

---

## 6. Especificações de caso de uso

### 6.1 Carolina Mason (RA 10771365) — UC03: Incluir obra

| Campo | Descrição |
|---|---|
| **Identificador** | UC03 |
| **Nome** | Incluir obra |
| **Ator principal** | Bibliotecário |
| **Atores secundários** | Nenhum |
| **Descrição** | O bibliotecário cadastra uma nova obra digitalizada no acervo, preenchendo os metadados e enviando o arquivo correspondente. |
| **Gatilho** | O bibliotecário clica em "Nova obra" no painel de gestão do acervo. |
| **Pré-condições** | O bibliotecário precisa estar autenticado (UC02) e já ter o arquivo digitalizado em mãos. |
| **Pós-condições (sucesso)** | A obra passa a existir no acervo, com metadados e arquivo salvos, e já pode ser consultada e lida. |
| **Pós-condições (falha)** | Nada é salvo: nem os metadados, nem o arquivo. |

**Fluxo principal**

1. O bibliotecário seleciona "Nova obra".
2. O sistema abre o formulário de cadastro.
3. O bibliotecário preenche os metadados — título, autor(es), idioma e categoria são obrigatórios; ano, editora, ISBN e descrição são opcionais.
4. O bibliotecário anexa o arquivo digitalizado e, se quiser, uma imagem de capa.
5. O bibliotecário confirma o cadastro.
6. O sistema valida os campos obrigatórios e o arquivo (formato aceito e tamanho dentro do limite).
7. O sistema checa se já existe alguma obra com o mesmo ISBN.
8. O sistema salva o arquivo e registra a obra no acervo.
9. O sistema grava a operação no log de auditoria.
10. O sistema confirma o sucesso e mostra os detalhes da obra recém-cadastrada.
11. Fim do caso de uso.

Pensamos nesse fluxo priorizando que o bibliotecário só precise passar por uma tela para concluir o cadastro — daí a etapa 3 reunir todos os metadados de uma vez, em vez de dividir em várias telas.

**Fluxos alternativos**

| ID | A partir do passo | Descrição |
|---|---|---|
| A1 | 3–5 | O bibliotecário desiste do cadastro no meio do processo. O sistema descarta o que foi digitado e volta ao painel. |
| A2 | 7 | O ISBN já existe no acervo. O sistema mostra os dados da obra existente e pergunta se o bibliotecário quer mesmo assim seguir com o cadastro (pode ser uma edição diferente do mesmo livro, por exemplo). Se confirmar, o fluxo volta ao passo 8. |
| A3 | 4 | O bibliotecário não envia capa. O sistema usa uma imagem padrão no lugar. |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 6 | Faltou preencher algum campo obrigatório — o sistema destaca o que falta e volta ao passo 3. |
| E2 | 6 | O arquivo enviado não é PDF nem EPUB — o sistema avisa quais formatos são aceitos e pede um novo arquivo. |
| E3 | 6 | O arquivo excede o tamanho máximo permitido — o sistema informa o limite e pede um novo arquivo. |
| E4 | 8 | Ocorre uma falha ao salvar (por exemplo, problema no armazenamento) — nada é registrado e o bibliotecário pode tentar de novo. |
| E5 | 2–8 | A sessão do bibliotecário expira no meio do processo — o sistema pede login novamente e, depois, tenta recuperar o que já tinha sido preenchido. |

**Regras de negócio**

- Só quem tem perfil de Bibliotecário pode incluir obras.
- Título, autor, idioma e categoria são sempre obrigatórios.
- O sistema verifica se o arquivo enviado não está corrompido antes de aceitar o cadastro.
- Toda inclusão fica registrada em log, com usuário, data/hora e a obra cadastrada — isso ajuda a rastrear alterações no acervo depois.

**Requisitos não funcionais relacionados**

Como o grupo definiu simplicidade, segurança e disponibilidade como critérios centrais de qualidade, esse caso de uso reflete isso da seguinte forma: o cadastro acontece numa única tela (simplicidade), o acesso é restrito por perfil e passa por HTTPS (segurança), e os arquivos incluídos entram automaticamente na rotina de backup (disponibilidade).

---

### 6.2 Dhara Dantas (RA 10780188) — UC06: Consultar obras

| Campo | Descrição |
|---|---|
| **Identificador** | UC06 |
| **Nome** | Consultar obras |
| **Atores principais** | Leitor e Bibliotecário |
| **Atores secundários** | Nenhum |
| **Descrição** | Caso de uso que permite buscar, filtrar e visualizar os detalhes das obras do acervo. |
| **Gatilho** | O usuário entra no catálogo ou digita algo na busca. |
| **Pré-condições** | O sistema precisa estar disponível e ter pelo menos uma obra cadastrada. Não é necessário login — inclusive um visitante pode consultar. |
| **Pós-condições (sucesso)** | O usuário consegue ver a lista de obras e, se quiser, os detalhes de uma delas. |
| **Pós-condições (falha)** | Nada muda no estado do sistema; o usuário apenas recebe um aviso do que deu errado. |

Escolhemos deixar esse caso de uso aberto a visitantes porque um dos objetivos do projeto, segundo a justificativa do próprio cliente, é justamente democratizar o acesso ao acervo — exigir cadastro só para consultar iria contra essa ideia.

**Fluxo principal**

1. O usuário acessa o catálogo.
2. O sistema mostra as obras disponíveis, paginadas e ordenadas por título.
3. O usuário digita um termo de busca (título, autor ou palavra-chave) e, se quiser, aplica filtros como categoria, idioma ou ano.
4. O sistema realiza a busca no acervo.
5. O sistema retorna a lista de resultados, com capa, título, autor e categoria de cada obra.
6. O usuário clica em uma obra específica.
7. O sistema mostra a página de detalhes, com metadados completos, descrição e comentários. As ações disponíveis variam conforme o perfil: leitor autenticado vê "ler", "salvar", "resumir" e "gerar questionário"; bibliotecário vê também "editar" e "remover".
8. Fim do caso de uso.

**Fluxos alternativos**

| ID | Passo | Descrição |
|---|---|---|
| A1 | 5 | A busca não retorna nenhum resultado. O sistema avisa e sugere revisar o termo ou remover filtros, voltando ao passo 3. |
| A2 | 5 | O usuário muda a ordenação da lista (por título, autor, ano ou mais recentes). |
| A3 | 5 | O usuário navega entre páginas de resultado. |
| A4 | 3 | O usuário limpa os filtros aplicados e volta a ver a listagem completa. |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 4 | A busca falha por indisponibilidade do sistema — é exibida uma mensagem de erro e o usuário pode tentar novamente. |
| E2 | 6 | A obra foi removida do acervo entre a busca e o clique — o sistema avisa que ela não está mais disponível e volta para a lista. |

**Regras de negócio**

- A busca ignora maiúsculas/minúsculas e acentuação.
- Os campos considerados na busca são título, autor, categoria e palavras-chave.
- O bibliotecário enxerga todas as obras cadastradas; o leitor só vê as que estão publicadas/disponíveis.
- A listagem é paginada — por exemplo, 20 obras por página, valor que pode ser ajustado depois.

**Requisitos não funcionais relacionados**

Este é provavelmente o caso de uso mais exigido em termos de desempenho, já que é o ponto de entrada da maior parte dos acessos: a busca precisa responder em poucos segundos mesmo em conexões mais lentas, funcionar em qualquer tela (simplicidade e responsividade) e continuar disponível mesmo que os serviços de IA estejam fora do ar — afinal, consultar e ler são as funções mais básicas do sistema.

---

### 6.3 Giovanna Cseri (RA 10771364) — UC09: Comentar obra

| Campo | Descrição |
|---|---|
| **Identificador** | UC09 |
| **Nome** | Comentar obra |
| **Ator principal** | Leitor |
| **Atores secundários** | Nenhum |
| **Descrição** | O leitor pode adicionar comentários numa obra, além de editar ou excluir os comentários que ele mesmo escreveu. |
| **Gatilho** | O leitor abre a seção de comentários na página de detalhes de uma obra. |
| **Pré-condições** | O leitor está autenticado (UC02) e a obra em questão existe no acervo. |
| **Pós-condições (sucesso)** | O comentário é criado, alterado ou removido, e a lista de comentários da obra reflete essa mudança. |
| **Pós-condições (falha)** | Nenhum comentário é alterado. |

**Fluxo principal (adicionar um comentário)**

1. O leitor abre a página de detalhes de uma obra (a partir do UC06).
2. O sistema mostra os comentários já existentes e um campo para escrever um novo.
3. O leitor escreve o texto e clica em "Publicar".
4. O sistema valida o texto (não pode estar vazio nem passar do limite de caracteres).
5. O sistema salva o comentário, associando autor, obra e data/hora.
6. O comentário aparece no topo da lista, e o campo de digitação é limpo.
7. Fim do caso de uso.

**Fluxos alternativos**

| ID | Ponto de partida | Descrição |
|---|---|---|
| A1 | Passo 2 | O leitor edita um comentário próprio: seleciona "Editar", altera o texto e confirma. O sistema valida (como no passo 4), salva e sinaliza o comentário como "editado". |
| A2 | Passo 2 | O leitor exclui um comentário próprio: seleciona "Excluir", confirma a ação e o sistema remove o comentário da lista. |
| A3 | Passo 2 | O leitor cancela a escrita ou a edição, e nada é salvo. |
| A4 | Passo 2 | A obra ainda não tem nenhum comentário — o sistema mostra algo como "Seja o primeiro a comentar". |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 4 | O campo de comentário está vazio — o sistema pede o texto e volta ao passo 3. |
| E2 | 4 | O texto ultrapassa o limite definido (por exemplo, 1.000 caracteres) — o sistema informa o limite e volta ao passo 3. |
| E3 | 3 | O leitor não está autenticado no momento de comentar — o sistema pede login e, depois de autenticado, retorna à obra mantendo o texto que já tinha sido digitado. |
| E4 | 5 | Falha ao salvar o comentário — o sistema informa o erro, mantém o texto no campo e permite tentar de novo. |
| E5 | A1 / A2 | O leitor tenta editar ou excluir um comentário que não é dele — essas opções simplesmente não aparecem para comentários de terceiros, e uma tentativa direta é bloqueada pelo sistema. |

**Regras de negócio**

- Só usuários autenticados podem comentar.
- Cada leitor só pode editar ou excluir os próprios comentários.
- Definimos um limite de 1.000 caracteres por comentário — número que pode ser revisto com o cliente.
- Consideramos, por padrão, que os comentários são públicos e visíveis a qualquer pessoa que acesse a obra; isso deveria ser confirmado antes de seguir para a implementação.
- Deixamos em aberto se o bibliotecário poderia remover comentários considerados inadequados, já que o enunciado não trata de moderação.

**Requisitos não funcionais relacionados**

Pensando em segurança, todo texto enviado pelo leitor precisa passar por sanitização antes de ser exibido, para evitar ataques como XSS, e a permissão de editar/excluir precisa ser checada no servidor (não só escondida na tela). Do ponto de vista de simplicidade, a ideia é que comentar leve no máximo dois cliques a partir da página da obra.

---

### 6.4 Natalia Ramos (RA 10771391) — UC10: Resumir obra com IA

| Campo | Descrição |
|---|---|
| **Identificador** | UC10 |
| **Nome** | Resumir obra com IA |
| **Ator principal** | Leitor |
| **Atores secundários** | Serviço de IA |
| **Descrição** | O leitor solicita um resumo do conteúdo de uma obra, gerado com apoio de inteligência artificial. |
| **Gatilho** | O leitor clica em "Resumir com IA", seja na página de detalhes da obra, seja durante a leitura (UC07). |
| **Pré-condições** | O leitor está autenticado; a obra tem texto que pode ser extraído; o Serviço de IA está disponível; e o leitor ainda não atingiu sua cota de uso de IA. |
| **Pós-condições (sucesso)** | O resumo é exibido ao leitor, claramente identificado como gerado por IA, e passa a ficar associado à obra. |
| **Pós-condições (falha)** | Nenhum resumo é gerado e a cota do leitor não é consumida. |

**Fluxo principal**

1. O leitor clica em "Resumir com IA".
2. O sistema pergunta o tamanho desejado do resumo: curto, médio ou detalhado.
3. O leitor escolhe o tamanho e confirma.
4. O sistema confere se o leitor ainda tem cota disponível.
5. O sistema verifica se já existe um resumo pronto para essa obra, no mesmo tamanho (isto é, se está em cache). Neste fluxo, não existe, então o processo continua.
6. O sistema extrai o texto da obra e envia ao Serviço de IA, junto com a instrução de resumo.
7. O Serviço de IA processa o conteúdo e devolve o resumo.
8. O sistema guarda esse resumo e desconta da cota do leitor.
9. O sistema exibe o resumo, com o aviso "Resumo gerado por IA — pode conter imprecisões".
10. Fim do caso de uso.

Um ponto que discutimos bastante ao especificar esse fluxo foi o cache do passo 5: como gerar resumo tem custo, faz sentido reaproveitar um resumo já gerado para a mesma obra em vez de chamar a IA de novo toda vez que outro leitor pedir.

**Fluxos alternativos**

| ID | Passo | Descrição |
|---|---|---|
| A1 | 5 | Já existe um resumo pronto para aquela obra e tamanho — o sistema mostra na hora, sem chamar o Serviço de IA e sem gastar cota do leitor. |
| A2 | 9 | O leitor copia o resumo ou salva junto com a obra na sua estante. |
| A3 | 2 | O leitor desiste e cancela o pedido — nada acontece. |
| A4 | 6 | A obra é muito extensa: o sistema divide o texto em partes, resume cada parte separadamente e depois junta tudo num resumo final. Se isso demorar mais que o esperado, o sistema avisa o andamento e notifica o leitor quando terminar. |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 6 | A obra não tem texto que possa ser extraído (por exemplo, foi digitalizada sem OCR) — o sistema informa que o resumo não está disponível para esse item. |
| E2 | 4 | O leitor já usou toda a cota de IA disponível — o sistema informa isso e quando a cota será renovada. |
| E3 | 7 | O Serviço de IA está fora do ar ou demora demais para responder — o sistema avisa a falha, não desconta cota e permite tentar novamente. |
| E4 | 7 | O Serviço de IA responde algo inválido ou vazio — tratado da mesma forma que E3. |
| E5 | 1 | O leitor não está autenticado — o sistema pede login e depois retorna à obra. |

**Regras de negócio**

- Só leitores autenticados podem usar recursos de IA.
- Todo conteúdo gerado por IA precisa estar claramente identificado como tal.
- Cada leitor tem uma cota de uso de IA (o valor exato ainda precisa ser definido com o cliente, já que depende do custo de operação).
- Resumos são armazenados para reaproveitamento, por obra e por tamanho escolhido.
- O conteúdo da obra só pode ser enviado ao Serviço de IA se a obra tiver autorização para esse tipo de uso — questão de direitos autorais que precisa ser esclarecida antes da implementação.

**Requisitos não funcionais relacionados**

Como esse caso de uso depende de um serviço externo, tratamos a disponibilidade com cuidado: uma falha no Serviço de IA não pode, em hipótese alguma, impedir o funcionamento das funções básicas (consultar e ler continuam funcionando normalmente). Em termos de desempenho, a expectativa é que um resumo curto fique pronto em cerca de 30 segundos, com algum indicador de progresso na tela. E, por segurança, a comunicação com o Serviço de IA acontece via HTTPS, sem enviar dados pessoais do leitor junto com o conteúdo da obra.

---

## 7. Pontos em aberto para validação com o cliente

Ao longo da modelagem, o grupo identificou algumas questões que não estão claras no enunciado e que precisariam ser confirmadas antes de seguir para as próximas fases do projeto:

1. O acervo terá obras protegidas por direitos autorais, ou só obras de domínio público? Isso muda bastante o tratamento de leitura, download e uso de IA sobre o conteúdo.
2. O sistema vai fazer OCR nas obras escaneadas? Isso é necessário tanto para a busca por texto quanto para a IA conseguir processar o conteúdo.
3. Vai existir algum tipo de moderação de comentários?
4. Qual seria, na prática, o limite de uso de IA por usuário?
5. O questionário gerado por IA (UC11) precisa seguir algum formato específico, como múltipla escolha ou perguntas discursivas?
