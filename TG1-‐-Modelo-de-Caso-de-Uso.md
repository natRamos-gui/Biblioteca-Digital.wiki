# TG1 — Modelo de Caso de Uso: Biblioteca Digital

**Disciplina:** ENGENHARIA DE SOFTWARE — **Turma:** 02H
**Integrantes:**
<img width="2400" height="1950" alt="diagrama-casos-de-uso" src="https://github.com/user-attachments/assets/cd87218f-a276-4e8d-ae11-bc03e19f8d4a" />
| Aluno | Nome | RA | Caso de uso especificado |
|---|---|---|---|
| Aluno 1 | Carolina Mason | 10771365 | UC03 — Incluir obra |
| Aluno 2 | Dhara Dantas | 10780188 | UC06 — Consultar obras |
| Aluno 3 | Giovanna Cseri | 10771364 | UC09 — Comentar obra |
| Aluno 4 | Natalia Ramos | 10771391 | UC10 — Resumir obra com IA |

---

## 1. Visão geral

A **Biblioteca Digital** é um sistema para gerenciar obras digitalizadas e permitir que leitores de qualquer lugar as acessem remotamente. Os **bibliotecários** incluem, atualizam, removem e consultam obras. Os **leitores** consultam, leem, salvam e comentam obras, além de gerar resumos e questionários com apoio de IA.

## 2. Atores

| Ator | Tipo | Descrição |
|---|---|---|
| **Leitor** | Primário | Estudante, pesquisador ou público em geral que consome o conteúdo do acervo. |
| **Bibliotecário** | Primário | Responsável pela gestão do acervo (inclusão/digitalização, atualização, remoção e consulta). |
| **Serviço de IA** | Secundário (sistema externo) | Gera resumos e questionários a partir do conteúdo das obras. |

## 3. Diagrama de caso de uso


**Legenda:**
- Bonecos representam **atores**; elipses representam **casos de uso**; o retângulo é a **fronteira do sistema**.
- Linhas contínuas são **associações** entre ator e caso de uso.
- `«include»`: o caso de uso de origem sempre executa o caso de uso de destino (autenticação obrigatória).
- `«extend»`: o caso de uso de origem (UC10) é uma extensão opcional do destino (UC07).

## 4. Catálogo de casos de uso

| ID | Caso de uso | Ator(es) | Descrição resumida | Especificado por |
|---|---|---|---|---|
| UC01 | Cadastrar-se | Leitor | Cria uma conta de leitor no sistema. | — |
| UC02 | Autenticar-se | Leitor, Bibliotecário | Valida credenciais e inicia a sessão conforme o perfil. | — |
| UC03 | Incluir obra | Bibliotecário | Cadastra uma nova obra com metadados e o arquivo digitalizado. | **Aluno 1** |
| UC04 | Atualizar obra | Bibliotecário | Altera metadados e/ou substitui o arquivo de uma obra existente. | — |
| UC05 | Remover obra | Bibliotecário | Retira uma obra do acervo. | — |
| UC06 | Consultar obras | Leitor, Bibliotecário | Busca e filtra obras do acervo e exibe seus detalhes. | **Aluno 2** |
| UC07 | Ler obra | Leitor | Abre e lê a obra online, no navegador. | — |
| UC08 | Salvar obra na estante | Leitor | Adiciona ou remove obras da lista pessoal do leitor. | — |
| UC09 | Comentar obra | Leitor | Adiciona, edita e exclui comentários em uma obra. | **Aluno 3** |
| UC10 | Resumir obra com IA | Leitor, Serviço de IA | Gera um resumo da obra usando IA. | **Aluno 4** |
| UC11 | Gerar questionário com IA | Leitor, Serviço de IA | Gera um questionário a partir de uma obra ou de um conjunto de obras. | — |

**Relacionamentos:**
- `«include»`: UC03, UC04, UC05, UC08, UC09, UC10 e UC11 exigem usuário autenticado (UC02).
- `«extend»`: UC10 estende UC07, pois o resumo é uma opção que o leitor pode acionar durante a leitura ou a partir dos detalhes da obra.

## 5. Premissas adotadas

Estas premissas foram adotadas por não estarem definidas no enunciado. Devem ser confirmadas com o cliente.

1. A **consulta** (UC06) e a **leitura** (UC07) são abertas a visitantes. Salvar, comentar e usar IA exigem login.
2. Bibliotecários têm contas criadas previamente. O autocadastro (UC01) é apenas para leitores.
3. Formatos aceitos para digitalização: PDF e EPUB.
4. O acervo é composto por obras de domínio público ou com autorização de distribuição.
5. A IA pode ter limite de uso por usuário (custo).

---

## 6. Especificações de caso de uso

### 6.1 Aluno 1 — Carolina Mason (RA 10771365) — UC03: Incluir obra

| Campo | Descrição |
|---|---|
| **Identificador** | UC03 |
| **Nome** | Incluir obra |
| **Ator principal** | Bibliotecário |
| **Atores secundários** | Nenhum |
| **Descrição** | Permite ao bibliotecário cadastrar uma nova obra digitalizada no acervo, informando seus metadados e enviando o arquivo. |
| **Gatilho** | O bibliotecário seleciona a opção "Nova obra" no painel de gestão do acervo. |
| **Pré-condições** | 1. O bibliotecário está autenticado (UC02). 2. O arquivo digitalizado está disponível no dispositivo do bibliotecário. |
| **Pós-condições (sucesso)** | A obra é registrada com seus metadados, o arquivo é armazenado e a obra fica disponível para consulta e leitura. |
| **Pós-condições (falha)** | Nenhuma obra é criada e nenhum arquivo é mantido no armazenamento. |

**Fluxo principal**

1. O bibliotecário seleciona "Nova obra".
2. O sistema exibe o formulário de cadastro.
3. O bibliotecário informa os metadados: título*, autor(es)*, ano de publicação, editora, idioma*, categoria*, ISBN e descrição (* obrigatórios).
4. O bibliotecário seleciona o arquivo digitalizado e, opcionalmente, uma imagem de capa.
5. O bibliotecário confirma o cadastro.
6. O sistema valida os campos obrigatórios, o formato e o tamanho do arquivo.
7. O sistema verifica se já existe obra com o mesmo ISBN.
8. O sistema armazena o arquivo e registra a obra no acervo.
9. O sistema registra a operação no log de auditoria.
10. O sistema exibe mensagem de sucesso e os detalhes da obra cadastrada.
11. O caso de uso é encerrado.

**Fluxos alternativos**

| ID | Passo | Descrição |
|---|---|---|
| A1 | 3 a 5 | **Cancelar cadastro:** o bibliotecário cancela. O sistema descarta os dados e retorna ao painel. |
| A2 | 7 | **ISBN duplicado:** o sistema informa que já existe uma obra com o mesmo ISBN e exibe seus dados. O bibliotecário pode (a) cancelar ou (b) confirmar o cadastro mesmo assim (ex.: edição diferente). Em (b), retorna ao passo 8. |
| A3 | 4 | **Sem capa:** o bibliotecário não envia capa. O sistema usa uma capa padrão. |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 6 | **Campos obrigatórios não preenchidos:** o sistema destaca os campos e retorna ao passo 3. |
| E2 | 6 | **Formato de arquivo não suportado:** o sistema informa os formatos aceitos (PDF, EPUB) e retorna ao passo 4. |
| E3 | 6 | **Arquivo acima do tamanho máximo:** o sistema informa o limite e retorna ao passo 4. |
| E4 | 8 | **Falha no armazenamento:** o sistema não registra a obra, informa o erro e permite nova tentativa. |
| E5 | 2 a 8 | **Sessão expirada:** o sistema redireciona ao login (UC02) e, após autenticação, restaura o formulário. |

**Regras de negócio**

- RN01: somente usuários com perfil Bibliotecário podem incluir obras.
- RN02: título, autor, idioma e categoria são obrigatórios.
- RN03: o sistema deve validar a integridade do arquivo (não corrompido e legível).
- RN04: toda inclusão deve ser registrada em log (usuário, data/hora, obra).

**Requisitos não funcionais relacionados**

- Segurança: acesso restrito por perfil e transmissão via HTTPS.
- Disponibilidade: arquivos incluídos entram na rotina de backup do acervo.
- Simplicidade: cadastro em uma única tela, com indicação do progresso do envio.

---

### 6.2 Aluno 2 — Dhara Dantas (RA 10780188) — UC06: Consultar obras

| Campo | Descrição |
|---|---|
| **Identificador** | UC06 |
| **Nome** | Consultar obras |
| **Atores principais** | Leitor, Bibliotecário |
| **Atores secundários** | Nenhum |
| **Descrição** | Permite buscar e filtrar obras do acervo e visualizar seus detalhes. |
| **Gatilho** | O usuário acessa o catálogo ou digita um termo na barra de busca. |
| **Pré-condições** | O sistema está disponível e há pelo menos uma obra cadastrada. (Não exige login para o leitor.) |
| **Pós-condições (sucesso)** | O usuário visualiza a lista de obras e/ou os detalhes da obra escolhida. |
| **Pós-condições (falha)** | Nenhuma alteração de estado; o usuário é informado do problema. |

**Fluxo principal**

1. O usuário acessa o catálogo de obras.
2. O sistema exibe as obras disponíveis, paginadas e ordenadas por título.
3. O usuário informa um termo de busca (título, autor ou palavra-chave) e, opcionalmente, aplica filtros (categoria, idioma, ano).
4. O sistema pesquisa no acervo.
5. O sistema exibe a lista de resultados com capa, título, autor e categoria.
6. O usuário seleciona uma obra.
7. O sistema exibe a página de detalhes: metadados completos, descrição e comentários. Também exibe as ações disponíveis conforme o perfil do usuário: ler, salvar, resumir e gerar questionário (leitor autenticado); editar e remover (bibliotecário).
8. O caso de uso é encerrado.

**Fluxos alternativos**

| ID | Passo | Descrição |
|---|---|---|
| A1 | 5 | **Nenhum resultado:** o sistema informa que nada foi encontrado e sugere revisar o termo ou remover filtros. Retorna ao passo 3. |
| A2 | 5 | **Reordenar resultados:** o usuário altera a ordenação (título, autor, ano, mais recentes). O sistema atualiza a lista. |
| A3 | 5 | **Paginar resultados:** o usuário navega entre páginas. O sistema exibe a página solicitada. |
| A4 | 3 | **Limpar filtros:** o usuário remove os filtros. O sistema volta à listagem completa (passo 2). |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 4 | **Falha na busca (indisponibilidade):** o sistema exibe mensagem de erro e permite nova tentativa. |
| E2 | 6 | **Obra removida durante a consulta:** o sistema informa que a obra não está mais disponível e retorna à lista. |

**Regras de negócio**

- RN01: a busca não diferencia maiúsculas/minúsculas nem acentuação.
- RN02: a busca considera título, autor, categoria e palavras-chave.
- RN03: o bibliotecário vê todas as obras cadastradas; o leitor vê somente obras publicadas/disponíveis.
- RN04: a lista é paginada (ex.: 20 obras por página).

**Requisitos não funcionais relacionados**

- Desempenho: resposta da busca em poucos segundos, mesmo com conexões lentas.
- Simplicidade: busca acessível a partir de qualquer tela e interface responsiva.
- Disponibilidade: a consulta deve permanecer disponível mesmo se os serviços de IA estiverem fora do ar.

---

### 6.3 Aluno 3 — Giovanna Cseri (RA 10771364) — UC09: Comentar obra

| Campo | Descrição |
|---|---|
| **Identificador** | UC09 |
| **Nome** | Comentar obra |
| **Ator principal** | Leitor |
| **Atores secundários** | Nenhum |
| **Descrição** | Permite ao leitor adicionar, editar e excluir seus comentários em uma obra. |
| **Gatilho** | O leitor acessa a seção de comentários na página de detalhes de uma obra. |
| **Pré-condições** | 1. O leitor está autenticado (UC02). 2. A obra existe no acervo. |
| **Pós-condições (sucesso)** | O comentário é criado, alterado ou removido e a lista de comentários da obra é atualizada. |
| **Pós-condições (falha)** | Nenhuma alteração é feita nos comentários. |

**Fluxo principal (adicionar comentário)**

1. O leitor acessa a página de detalhes de uma obra (UC06).
2. O sistema exibe a lista de comentários existentes e o campo para novo comentário.
3. O leitor digita o texto e seleciona "Publicar".
4. O sistema valida o texto (não vazio e dentro do limite de caracteres).
5. O sistema registra o comentário com autor, obra e data/hora.
6. O sistema exibe o comentário na lista, no topo, e limpa o campo de digitação.
7. O caso de uso é encerrado.

**Fluxos alternativos**

| ID | Passo | Descrição |
|---|---|---|
| A1 | 2 | **Editar comentário:** o leitor seleciona "Editar" em um comentário seu. O sistema exibe o texto em modo de edição. O leitor altera e confirma. O sistema valida (passo 4), salva e marca o comentário como "editado". |
| A2 | 2 | **Excluir comentário:** o leitor seleciona "Excluir" em um comentário seu. O sistema pede confirmação. Após confirmar, o sistema remove o comentário e atualiza a lista. |
| A3 | 2 | **Cancelar:** o leitor cancela a escrita ou a edição. O sistema descarta as alterações. |
| A4 | 2 | **Obra sem comentários:** o sistema exibe a mensagem "Seja o primeiro a comentar". |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 4 | **Comentário vazio:** o sistema informa que o texto é obrigatório e retorna ao passo 3. |
| E2 | 4 | **Comentário acima do limite (ex.: 1.000 caracteres):** o sistema informa o limite e retorna ao passo 3. |
| E3 | 3 | **Usuário não autenticado:** o sistema redireciona ao login (UC02) e, após autenticação, retorna à obra mantendo o texto digitado. |
| E4 | 5 | **Falha ao salvar:** o sistema informa o erro, mantém o texto no campo e permite nova tentativa. |
| E5 | A1, A2 | **Comentário de outro usuário:** o sistema não exibe as opções de editar/excluir. Tentativas diretas são bloqueadas (acesso negado). |

**Regras de negócio**

- RN01: apenas usuários autenticados podem comentar.
- RN02: o leitor só pode editar e excluir seus próprios comentários.
- RN03: o comentário tem no máximo 1.000 caracteres (valor a confirmar com o cliente).
- RN04: comentários são públicos e visíveis a todos os usuários que consultam a obra (a confirmar).
- RN05: o bibliotecário pode excluir comentários inadequados (moderação; a confirmar com o cliente).

**Requisitos não funcionais relacionados**

- Segurança: sanitização do texto contra XSS e autorização verificada no servidor.
- Privacidade (LGPD): o nome exibido no comentário deve seguir a configuração de privacidade do usuário.
- Simplicidade: comentar em até dois cliques a partir da página da obra.

---

### 6.4 Aluno 4 — Natalia Ramos (RA 10771391) — UC10: Resumir obra com IA

| Campo | Descrição |
|---|---|
| **Identificador** | UC10 |
| **Nome** | Resumir obra com IA |
| **Ator principal** | Leitor |
| **Atores secundários** | Serviço de IA |
| **Descrição** | Permite ao leitor gerar, com auxílio de IA, um resumo do conteúdo de uma obra do acervo. |
| **Gatilho** | O leitor seleciona "Resumir com IA" na página de detalhes da obra ou durante a leitura (UC07). |
| **Pré-condições** | 1. O leitor está autenticado (UC02). 2. A obra possui texto extraível. 3. O serviço de IA está disponível. 4. O leitor não excedeu sua cota de uso de IA. |
| **Pós-condições (sucesso)** | O resumo é exibido ao leitor, identificado como gerado por IA, e fica associado à obra. |
| **Pós-condições (falha)** | Nenhum resumo é gerado e a cota do leitor não é consumida. |

**Fluxo principal**

1. O leitor seleciona "Resumir com IA".
2. O sistema exibe as opções de resumo: tamanho (curto, médio, detalhado).
3. O leitor escolhe o tamanho e confirma.
4. O sistema verifica a cota de uso de IA do leitor.
5. O sistema verifica se já existe resumo gerado para a obra com o mesmo tamanho (cache). Como não existe, prossegue.
6. O sistema extrai o texto da obra e o envia ao Serviço de IA com a instrução de resumo.
7. O Serviço de IA processa o conteúdo e retorna o resumo.
8. O sistema armazena o resumo e registra o consumo da cota do leitor.
9. O sistema exibe o resumo com o aviso "Resumo gerado por IA — pode conter imprecisões".
10. O caso de uso é encerrado.

**Fluxos alternativos**

| ID | Passo | Descrição |
|---|---|---|
| A1 | 5 | **Resumo já existente:** o sistema exibe imediatamente o resumo armazenado, sem chamar o Serviço de IA e sem consumir cota. |
| A2 | 9 | **Copiar ou salvar resumo:** o leitor copia o texto ou o salva na sua estante junto à obra. |
| A3 | 2 | **Cancelar:** o leitor cancela. Nenhuma ação é executada. |
| A4 | 6 | **Obra extensa:** o sistema divide o texto em partes, resume cada uma e consolida o resultado. Se demorar, informa o andamento e notifica o leitor quando concluir. |

**Fluxos de exceção**

| ID | Passo | Descrição |
|---|---|---|
| E1 | 6 | **Obra sem texto extraível (ex.: digitalização sem OCR):** o sistema informa que o recurso não está disponível para essa obra. |
| E2 | 4 | **Cota de uso excedida:** o sistema informa o limite atingido e quando será renovado. |
| E3 | 7 | **Serviço de IA indisponível ou tempo esgotado:** o sistema informa a falha, não consome cota e permite nova tentativa. |
| E4 | 7 | **Resposta inválida ou vazia da IA:** o sistema descarta o resultado e trata como E3. |
| E5 | 1 | **Usuário não autenticado:** o sistema redireciona ao login (UC02) e retorna à obra. |

**Regras de negócio**

- RN01: apenas leitores autenticados podem usar recursos de IA.
- RN02: todo conteúdo gerado deve ser identificado como gerado por IA.
- RN03: cada usuário tem cota de uso de IA (valor a definir com o cliente).
- RN04: resumos gerados são armazenados para reaproveitamento (cache) por obra e tamanho.
- RN05: o conteúdo da obra só é enviado ao Serviço de IA se a obra permitir esse uso (direitos autorais).

**Requisitos não funcionais relacionados**

- Desempenho: resumos curtos em até ~30 segundos, com indicador de progresso.
- Disponibilidade: a falha do Serviço de IA não pode afetar consulta, leitura e demais funções.
- Segurança e privacidade: comunicação com o Serviço de IA via HTTPS e sem envio de dados pessoais do leitor.

---

## 7. Pontos em aberto para validação com o cliente

1. O acervo inclui obras protegidas por direitos autorais? Isso afeta leitura, download e uso de IA.
2. O sistema fará OCR das obras escaneadas? Isso é necessário para busca em texto e para a IA.
3. Comentários terão moderação?
4. Qual o limite de uso de IA por usuário?
5. O questionário gerado por IA (UC11) terá formato definido (múltipla escolha, discursivo)?
