# Flashcards V1 — design

Data: 2026-12-07 · Tamanho: projeto (app novo, repositório `MyFlashcards`) · Status: aprovado pelo usuário na conversa; este documento registra o que foi decidido.

Levantamento que originou este design (funcionalidades do Anki, recomendações e discussão): doc "Flashcards — levantamento de funcionalidades e plano" no Claude.

## Intenção

App web pessoal de flashcards com repetição espaçada, no estilo do Anki, para estudar **inglês** e **conceitos de programação** no celular e no computador. O usuário é desenvolvedor e constrói os próprios sistemas (treino `gym`, finanças `account`, inglês `MyEnglish`) para:

- ganhar experiência criando sistemas do zero;
- testar recursos da Cloudflare e do Supabase (na V1 só o básico; os experimentos ficam para depois);
- ter liberdade para criar funcionalidades do jeito dele;
- usar no computador e no celular, com os dados sincronizados.

Ele **não usa o Anki** hoje. O app começa do zero, sem histórico para importar.

## Objetivos da V1

- Perfis (ex.: "Inglês", "Programação"), cada um com as próprias opções de estudo.
- Cartões de frente e verso em Markdown simples, com tags e aviso de duplicado.
- Sessão de estudo do perfil inteiro **ou** de uma tag: mostrar a resposta, avaliar em 4 botões com o próximo intervalo à vista, desfazer, editar e suspender.
- Agendamento FSRS (biblioteca `ts-fsrs`), com o histórico completo de respostas salvo.
- Sequência de dias usa o dia de estudo (virada às 4h).
- Importar cartões em lote de um `.txt` no formato de texto do Anki.
- Lista de cartões com busca e filtros.
- Números do dia e sequência de dias estudados.
- Mesma stack, convenções e design do `MyEnglish`.

## Fora do escopo da V1

- Integração com o `MyEnglish` ou com qualquer outro app. **Os sistemas são independentes.** O `MyEnglish` serve só de referência técnica e visual; as palavras chegam ao Flashcards pela importação manual do arquivo.
- Estudar sem internet, PWA.
- Edge Functions, Workers com rotas `/api`, Workers AI, Realtime, Storage (experimentos para depois da V1).
- Geração de frases por IA.
- Sub-baralhos (hierarquia dentro do perfil).
- Treino livre de uma tag (revisar cartões não vencidos sem mexer no agendamento).
- Cartão invertido, resposta digitada, omissão de palavras (cloze), oclusão de imagem.
- Áudio de pronúncia (primeiro item depois da V1).
- Imagens e qualquer mídia.
- Colorir a sintaxe nos blocos de código.
- Importar `.apkg`, exportar, ações em lote, gráficos, otimização dos parâmetros do FSRS, reagendar ou "esquecer" cartão, enterrar, flags.
- Tela de criar conta (contas são criadas no painel do Supabase, como nos outros apps).

## O que não pode acontecer

- Um cartão mudar de estado sem deixar a resposta no histórico, ou o contrário.
- Uma sessão por tag furar os limites diários do perfil ou mostrar cartões que não vencem hoje.
- Texto de cartão virar HTML executável (o conteúdo é do usuário, mas importado de arquivo; todo texto passa por `esc()` antes do Markdown).
- Qualquer acesso do papel `anon` ao schema, ou chave `service_role` no código.
- Dependência nova além de `supabase-js` e `ts-fsrs`, etapa de build ou divisão do `index.html`.
- `toISOString()` usado para obter um **dia** (muda o dia à noite no Brasil).

## Restrições

- **Um único `index.html`** (HTML, CSS e ES module), sem build, bundler, `package.json` nem código de servidor.
- **Bibliotecas pelo jsDelivr com versão fixa:** `@supabase/supabase-js@2` (como no `MyEnglish`) e `ts-fsrs` (versão definida na Fase 1, abaixo).
- **Supabase:** o mesmo projeto do `MyEnglish`, `gym` e `account` (`https://aqymnknfwjiyhqzwyuas.supabase.co`, chave *publishable* já usada no `MyEnglish`). Schema novo **`flashcards`**, adicionado em *Exposed schemas* **junto** com `public`, `financas` e `english`. Auth com e-mail/senha e Google, mesmo usuário dos outros apps.
- **Cloudflare Workers** com assets estáticos, worker `flashcards`, domínio `flashcards.julianodrebel.com.br` (a zona já está na Cloudflare). Deploy pelo push para o GitHub, nunca da máquina local.
- **Convenções de código do `MyEnglish/CLAUDE.md`**: nomes em português, colunas do banco em inglês, `carregarX()`/`desenharX()`, estado em `let` no módulo, `innerHTML` com template string e `esc()`, delegação de eventos, `aviso()`, `$`/`$$`, 2 espaços, aspas simples, ponto e vírgula.
- **Design do `MyEnglish/DESIGN.md`**: mesmos tokens, fontes, componentes e regras (tema escuro, laranja = fazer agora, verde = feito, mobile-first com um breakpoint em 960 px, alvos de toque ≥ 44 px, inputs ≥ 16 px).
- Interface em português do Brasil.

## Abordagens consideradas

| | Abordagem | Trade-off |
| --- | --- | --- |
| **A (escolhida)** | Igual aos outros apps: site estático + `supabase-js`, com duas funções SQL no banco como única novidade | Mais rápido de entregar; testa pouco de recurso novo das plataformas |
| B | Explorar o Supabase: Edge Function (IA com chave no servidor), Realtime, Storage | Mais aprendizado de Supabase; mais peças antes de poder estudar |
| C | Explorar a Cloudflare: Worker com rotas `/api`, Workers AI | Mais aprendizado de Cloudflare; introduz código de servidor no repositório |

O usuário escolheu **A** para a V1 e guardou B e C como experimentos para depois.

Dentro de A, descartados: escrever o FSRS à mão (fórmulas fáceis de errar, sem ganho), usar SM-2 (mais revisões para a mesma retenção), sub-baralhos (decidido: tags bastam), offline (decidido: V1 online).

## Decisões do usuário

- Começa do zero; não usa o Anki.
- V1 segue o caminho A.
- V1 online, como os outros apps.
- Sem integração com o `MyEnglish`; cada sistema é independente.
- Tags nos cartões e estudo por tag, **além** de estudar o perfil inteiro sem escolher tag.
- Sessão por tag = só o que vence hoje naquela tag, dentro dos limites do perfil (opção A). Treino livre fica para depois.
- Assuntos: inglês e conceitos de programação.
- Pasta do projeto: `C:\Fontes\MyFlashcards` (repositório GitHub `julianodrebel/MyFlashcards`).

## Decisões minhas (o usuário pode corrigir)

- Markdown simples nos cartões (por causa de programação).
- FSRS-6 via `ts-fsrs`, com o estado completo do cartão guardado em `jsonb`.
- Gravar resposta, desfazer e criar notas por funções SQL `security definer` (transação única); o banco impede mudar o agendamento sem histórico.
- Desfazer de um passo, só dentro da sessão.
- Dia de estudo começa às 4h.
- Nome "Flashcards", worker e schema `flashcards`, domínio `flashcards.julianodrebel.com.br`.
- Áudio de pronúncia, cartão invertido e resposta digitada ficam depois da V1.

## Design

### Projeto e hospedagem

Arquivos na raiz do repositório, no formato do `MyEnglish`:

- `index.html` — o app inteiro.
- `wrangler.jsonc` — `name: "flashcards"`, `assets.directory: "."`, rota `flashcards.julianodrebel.com.br` com `custom_domain: true`, `previews: {}`, `compatibility_date` do dia da criação.
- `.assetsignore` — igual ao do `MyEnglish` (só `index.html` vai para o site).
- `.gitignore` — igual ao do `MyEnglish`.
- `CLAUDE.md` (pt-BR), `DESIGN.md` (pt-BR), `README.md` (inglês, com o script SQL completo e idempotente).
- `docs/superpowers/specs/` e `docs/superpowers/plans/`.

**Git:** o repositório nasceu com a branch `main` (não `master`) e só um commit inicial. Produção = `main`. Criar `develop` a partir de `main` como integração, com branches de feature saindo dela, como no `MyEnglish`. Commits em inglês, Conventional Commits. **Commit, push e merge só quando o usuário pedir** — push é deploy.

### Banco: schema `flashcards`

Convenções em todas as tabelas: `user_id uuid not null default auth.uid() references auth.users (id) on delete cascade`; RLS ligada com policies `(select auth.uid()) = user_id` por comando; `revoke all` de `anon`; `grant` para `authenticated` só nos comandos listados; `grant all` para `service_role`. O app nunca envia `user_id`.

#### `profiles` — um perfil por linha

| Coluna | Tipo | Regra / padrão |
| --- | --- | --- |
| `id` | `uuid` | PK, `gen_random_uuid()` |
| `user_id` | `uuid` | padrão acima |
| `name` | `text` | obrigatório, 1–60 caracteres, único por usuário (`unique (user_id, name)`) |
| `language` | `text` | opcional, tag BCP-47 (`en-US`); vira `lang` no texto do cartão |
| `new_per_day` | `smallint` | 20, entre 0 e 9999 |
| `reviews_per_day` | `smallint` | 200, entre 0 e 9999 |
| `desired_retention` | `numeric(3,2)` | 0.90, entre 0.70 e 0.99 |
| `learning_steps` | `text[]` | `{1m,10m}`; cada item casa com `^[0-9]+[mhd]$` |
| `relearning_steps` | `text[]` | `{10m}`; mesma regra |
| `maximum_interval` | `integer` | 36500 (dias), entre 1 e 36500 |
| `position` | `integer` | ordem na tela inicial |
| `archived_at` | `timestamptz` | null = ativo |
| `created_at` | `timestamptz` | `now()` |

Permissões: select, insert, update, delete. Apagar o perfil apaga em cascata notas, cartões e respostas.

#### `notes` — o conteúdo

| Coluna | Tipo | Regra |
| --- | --- | --- |
| `id` | `uuid` | PK |
| `user_id` | `uuid` | padrão |
| `profile_id` | `uuid` | `references flashcards.profiles on delete cascade` |
| `front` | `text` | obrigatório, até 10.000 caracteres, Markdown simples |
| `back` | `text` | obrigatório, até 10.000 caracteres, Markdown simples |
| `front_key` | `text` | frente normalizada para detectar duplicado (preenchida pelo app, ver *Duplicados*) |
| `tags` | `text[]` | `{}`; tags sem espaço, minúsculas |
| `created_at`, `updated_at` | `timestamptz` | `updated_at` por trigger, como o `touch_updated_at` do `MyEnglish` |

Índices: `(profile_id, front_key)`; GIN em `tags`. Permissões: select, insert, update, delete.

#### `cards` — o que é estudado

Na V1 cada nota tem exatamente um cartão (`kind = 'forward'`). A separação existe para o cartão invertido entrar depois sem migrar dados.

| Coluna | Tipo | Regra |
| --- | --- | --- |
| `id` | `uuid` | PK |
| `user_id` | `uuid` | padrão |
| `note_id` | `uuid` | `references flashcards.notes on delete cascade`; `unique (note_id, kind)` |
| `profile_id` | `uuid` | cópia do perfil da nota, para a fila; mantida por trigger quando `notes.profile_id` muda |
| `kind` | `text` | `'forward'` (check com a lista de tipos) |
| `fsrs` | `jsonb` | **estado completo do cartão como a `ts-fsrs` devolve** (fonte da verdade do agendamento) |
| `state` | `smallint` | 0 novo, 1 aprendendo, 2 revisão, 3 reaprendendo (cópia de `fsrs`, para consultas) |
| `due` | `timestamptz` | cópia de `fsrs` |
| `reps`, `lapses` | `integer` | cópias de `fsrs` |
| `last_review` | `timestamptz` | cópia de `fsrs`, null se novo |
| `suspended` | `boolean` | false |
| `new_order` | `bigint` | ordem de apresentação dos novos; o app grava `Date.now() * 1000 + índice` na criação |
| `created_at` | `timestamptz` | `now()` |

Índices: `(profile_id, state, due)`, `(profile_id, new_order) where state = 0`. Permissões: **select** e **update só da coluna `suspended`** (`grant update (suspended)`). Criar, mudar o agendamento e apagar não são diretos: cartões nascem por `create_notes`, mudam de estado só por `answer_card`/`undo_review` e somem com a nota (cascata). Assim o banco garante que o estado do cartão e o histórico mudam juntos.

> Por que `jsonb`: o formato do cartão da `ts-fsrs` v6 e dos modelos FSRS-6/FSRS-7 muda de campo para campo. Guardar o objeto inteiro desacopla o banco da versão da biblioteca; as colunas copiadas servem só para filtrar e ordenar. Datas dentro do `jsonb` são gravadas em ISO e reconvertidas em `Date` ao carregar.

#### `reviews` — uma linha por resposta

| Coluna | Tipo | Regra |
| --- | --- | --- |
| `id` | `uuid` | PK |
| `user_id` | `uuid` | padrão |
| `card_id` | `uuid` | `references flashcards.cards on delete cascade` |
| `profile_id` | `uuid` | perfil no momento da resposta (para contagens do dia sem join) |
| `rating` | `smallint` | 1 Errei, 2 Difícil, 3 Bom, 4 Fácil |
| `state_before` | `smallint` | estado do cartão antes da resposta (0 a 3) |
| `card_before` | `jsonb` | linha do cartão antes da resposta (`fsrs`, `state`, `due`, `reps`, `lapses`, `last_review`): base do desfazer |
| `revlog` | `jsonb` | registro de revisão devolvido pela `ts-fsrs` (base para otimizar o FSRS depois) |
| `reviewed_at` | `timestamptz` | `now()` |
| `duration_ms` | `integer` | tempo entre mostrar a frente e responder, limitado a 600.000 |

Índices: `(profile_id, reviewed_at)`, `(card_id, reviewed_at desc)`. Permissões: **só select** para `authenticated`; insert e delete acontecem só pelas funções abaixo.

#### `user_state` — uma linha por usuário

| Coluna | Tipo | Regra |
| --- | --- | --- |
| `user_id` | `uuid` | PK, padrão |
| `day_starts_at` | `smallint` | 4, entre 0 e 23 (hora local em que o dia de estudo vira) |
| `last_profile_id` | `uuid` | último perfil estudado, `on delete set null` |
| `updated_at` | `timestamptz` | trigger |

Permissões: select, insert, update. Na V1 `day_starts_at` não tem tela; existe para não ficar fixo no código.

#### Funções (plpgsql, `security definer`, `set search_path = ''`)

Como `authenticated` não escreve direto em `cards` (fora `suspended`) nem em `reviews`, as funções são `security definer` e fazem a checagem que a RLS faria: toda linha lida ou escrita precisa ter `user_id = auth.uid()` (perfil, nota, cartão e resposta), senão lançam erro; `auth.uid()` nulo também é erro. `revoke execute ... from public, anon`; `grant execute ... to authenticated`. O trigger que copia `notes.profile_id` para `cards.profile_id` também é `security definer` (e só age quando o novo perfil é do mesmo usuário, o que a RLS de `notes` já garante).

- **`flashcards.create_notes(p_profile_id uuid, p_notes jsonb) returns integer`** — recebe uma lista `[{front, back, front_key, tags, new_order, fsrs, due}]`, insere cada nota e o cartão `forward` dela (estado novo) numa transação e devolve quantas criou. Usada pelo editor (lista de 1) e pela importação. O `fsrs` do cartão novo vem do app (`ts-fsrs` cria o cartão vazio).
- **`flashcards.answer_card(p_card_id uuid, p_fsrs jsonb, p_state smallint, p_due timestamptz, p_reps integer, p_lapses integer, p_last_review timestamptz, p_rating smallint, p_revlog jsonb, p_duration_ms integer) returns uuid`** — trava o cartão (`for update`), guarda a linha atual em `card_before`, atualiza o cartão, insere a resposta e devolve o `id` da resposta. Se o cartão não existir (ou for de outro usuário), lança erro.
- **`flashcards.undo_review(p_review_id uuid) returns void`** — só aceita a resposta mais recente daquele cartão; restaura o cartão a partir de `card_before` e apaga a resposta. Caso contrário, lança erro.

O cálculo do agendamento fica **no navegador** (`ts-fsrs`); o banco só grava o resultado.

### Agendamento (FSRS)

- Biblioteca `ts-fsrs`, licença MIT, carregada como ES module do jsDelivr com **versão fixa**. Preferência: `6.0.1` com o modelo **FSRS-6** (o mesmo do Anki desde a 25.07). A primeira tarefa da Fase 1 é um teste no navegador; se a v6 não carregar sem build ou se a API não servir, usar `5.4.2` (também FSRS-6). A escolha final e o motivo vão para o `CLAUDE.md`.
- Configuração do agendador montada a partir do perfil: retenção desejada, passos de aprendizado e de reaprendizado, intervalo máximo, passos curtos ligados (`enableShortTerm`), fuzz ligado.
- Ao mostrar a resposta, o app chama a prévia da biblioteca para as 4 notas e mostra o intervalo de cada botão (`<1 min`, `10 min`, `3 d`, `2 m`, `1,2 a`).
- Mudar as opções do perfil vale para as próximas respostas; não reagenda os cartões existentes.

### Dia de estudo

- O dia de estudo vai de `day_starts_at` (4h) até `day_starts_at` do dia seguinte, **no fuso do aparelho**.
- `inicioDoDia(agora)`: hoje às 4h se já passou das 4h, senão ontem às 4h. `fimDoDia = inicioDoDia + 1 dia`. São instantes (`Date`); podem ir ao banco como ISO. Para **rótulos de dia** (sequência, "hoje"), usar `isoLocal()` como no `MyEnglish`.

### Fila de uma sessão

Uma sessão é de um perfil, com ou sem uma tag. Ao abrir, o app monta a fila:

1. **Contagens do dia no perfil** (sempre o perfil inteiro, mesmo numa sessão por tag): novos já introduzidos hoje = respostas do perfil desde `inicioDoDia` com `state_before = 0`; revisões já feitas hoje = respostas com `state_before = 2`.
2. **Novos restantes** = `new_per_day − novos de hoje` (mínimo 0). **Revisões restantes** = `reviews_per_day − revisões de hoje` (mínimo 0).
3. **Aprendendo/reaprendendo** (`state in (1,3)`, `due < fimDoDia`): todos, sem limite.
4. **Revisões** (`state = 2`, `due < fimDoDia`): ordenadas por `due`, até as revisões restantes.
5. **Novos** (`state = 0`): ordenados por `new_order`, até os novos restantes.
6. Sempre `suspended = false`. Com tag: só cartões cuja nota tem a tag (`notes.tags @> '{tag}'`).

**Ordem de apresentação:** primeiro qualquer cartão em passo curto já vencido (`due <= agora`); depois revisões; depois novos. Cartão respondido que volta a vencer hoje (passo curto) reentra na fila pelo `due`. Se só restarem cartões em passo curto ainda não vencidos, mostra o próximo se faltarem até 20 min (como o Anki); senão a tela diz em quanto tempo volta e oferece "Encerrar".

**Fim:** "Pronto por hoje" com quantos cartões foram estudados na sessão e quantos vencem amanhã no perfil.

A fila é montada no cliente; o volume esperado é de milhares de cartões por perfil.

### Telas

Navegação como o `MyEnglish`: barra inferior no celular, barra lateral no desktop, três abas.

| Tela | Conteúdo | Ação principal |
| --- | --- | --- |
| **Estudar** (aba inicial) | Avatar e menu da conta no topo (e-mail, Sair). Um cartão por perfil ativo com os números de hoje: novos · aprendendo · a revisar (já respeitando os limites). Seletor de tag opcional ("Todas as tags" por padrão, depois as tags do perfil). "Novo perfil". Perfis arquivados num item recolhido no fim | "Estudar" no perfil com pendências (laranja); perfil em dia mostra "em dia" com check (verde) |
| **Sessão de estudo** | Topo: voltar, nome do perfil (e tag), contadores restantes, menu ⋯ (Editar, Suspender, Desfazer). Frente; "Mostrar resposta" grande embaixo. Depois: verso abaixo de uma linha e 4 botões com o intervalo (Errei, Difícil, **Bom** como primário, Fácil) | "Mostrar resposta", depois "Bom" |
| **Cartões** | Busca (frente e verso, sem acento e maiúscula), filtros: perfil, tag, estado (novo, aprendendo, revisão, suspenso, muitos erros = `lapses >= 8`). Lista com frente, perfil, tags e estado. Tocar abre o editor | "Adicionar cartão"; "Importar" |
| **Editor de cartão** (diálogo) | Perfil, frente, verso, tags (texto separado por espaço). Aviso de duplicado ao sair do campo frente ("Já existe um cartão com essa frente neste perfil"), sem impedir salvar. No cartão existente: suspender/reativar e apagar (com confirmação) | "Salvar" |
| **Importar** (diálogo) | Perfil de destino, escolher arquivo `.txt`/`.csv` ou colar texto, prévia: N novos, M duplicados (pulados), linhas com erro (com número da linha e motivo) | "Importar N cartões" |
| **Opções do perfil** (diálogo, aberto do cartão do perfil) | Nome, idioma (opcional), novos/dia, revisões/dia, retenção (%), passos, passos de reaprendizado, intervalo máximo (dias). Arquivar/desarquivar. Apagar (confirmação com o total de cartões) | "Salvar" |
| **Progresso** | Estudados hoje (respostas desde `inicioDoDia`), % sem "Errei" hoje, sequência, e por perfil: total de cartões por estado (novo, aprendendo, revisão, suspenso) | — |

- **Desfazer:** um passo só, guardado na memória da sessão: a última resposta dada naquela sessão (menu ⋯ e `Ctrl+Z`/`z`). Chama `undo_review` e devolve o cartão ao topo da fila. Depois de desfazer, não há outro desfazer até a próxima resposta. Recarregar a página ou sair da sessão perde o desfazer (de propósito).
- **Editar durante o estudo:** abre o editor; ao salvar, o cartão atual é redesenhado.
- **Suspender durante o estudo:** tira o cartão da fila e mostra o próximo.
- **Atalhos (desktop):** espaço ou Enter mostra a resposta; 1 a 4 respondem; `Ctrl+Z`/`z` desfaz. Atalhos desligados com diálogo aberto ou foco em campo.
- **Sincronização:** ao voltar a aba para visível (`visibilitychange`), recarregar as contagens da aba Estudar; uma sessão aberta recarrega a fila.
- **Tela muda antes do banco** (como no `MyEnglish`): ao responder, mostra o próximo cartão já; se `answer_card` falhar, avisa ("Não foi possível salvar a resposta: …"), devolve o cartão à fila e mantém o estado anterior.

### Markdown simples

Renderizador próprio, sem biblioteca. Sempre **`esc()` primeiro**, depois:

1. Blocos de código cercados por ```` ``` ```` (linha de abertura pode ter a linguagem, que é ignorada) → `<pre><code>`, recuo e quebras preservados, rolagem horizontal, nada processado dentro.
2. Código em linha `` `x` `` → `<code>`.
3. `**negrito**` → `<strong>`; `*itálico*` ou `_itálico_` → `<em>`.
4. Quebras de linha → `<br>` (fora dos blocos).

Sem links, listas, títulos ou imagens na V1. Fonte monoespaçada: token novo no `DESIGN.md` (pilha do sistema, ex.: `ui-monospace, SFMono-Regular, Consolas, monospace`). Se o perfil tem idioma, o texto do cartão recebe `lang` com ele; os blocos de código não recebem `lang`.

### Duplicados

`front_key` = frente em minúsculas, sem acentos (mesma `normalizar()` do `MyEnglish`), sem marcas de Markdown (`*`, `_`, `` ` ``), com espaços colapsados e aparados. Duplicado = mesma `front_key` no mesmo perfil.

- Editor: avisa, não impede.
- Importação: pula duplicados do perfil **e** repetições dentro do próprio arquivo (fica a primeira).

### Importação (formato de texto do Anki)

- Cabeçalhos no topo do arquivo, linhas `#chave:valor`: `#separator` (`Tab`, `Comma`, `Semicolon`, `Pipe`, `Colon`, `Space` ou o próprio caractere; sem cabeçalho = tab se a primeira linha de dados tiver tab, senão vírgula), `#html` (`true`/`false`, padrão `false`), `#tags` (tags separadas por espaço aplicadas a todas as linhas), `#tags column` (número da coluna com as tags da linha). `#columns`, `#deck`, `#notetype`, `#guid column` e outros são ignorados.
- Campos: coluna 1 = frente, coluna 2 = verso; demais ignoradas (salvo `#tags column`). Campo entre aspas duplas pode conter separador e quebra de linha; `""` dentro dele é uma aspa.
- Com `#html:true`: `<br>` (e variações) vira quebra de linha, as outras tags HTML são removidas e as entidades `&lt; &gt; &amp; &quot; &nbsp;` são decodificadas.
- Linha vazia é ignorada. Linha com menos de 2 campos ou com frente/verso vazio = erro (aparece na prévia e não é importada).
- Tags finais = tags do cabeçalho + da coluna, em minúsculas, sem repetição.
- Os cartões entram como novos, na ordem do arquivo (`new_order` crescente), via `create_notes` em lotes de até 500.
- Exemplo que precisa funcionar sem mudança: o arquivo gerado pelo prompt do `MyEnglish` (`#separator:tab`, `#html:false`, `#tags:english semana-N <grupo>`, uma linha `palavra<TAB>frase`).

### Validação de campos

- Perfil: nome obrigatório e único; números dentro das faixas da tabela; passos no formato `1m`, `10m`, `1h`, `1d`, separados por espaço na tela.
- Cartão: frente e verso obrigatórios.
- Erros de validação aparecem no diálogo (`.erro-dialogo`), como no `MyEnglish`.

## Documentação

- `README.md` (inglês): descrição, *Features*, como rodar local, *Supabase setup* com o script SQL completo e idempotente (schema, tabelas, índices, triggers, funções, grants, RLS, conferência no fim), *Upgrading an existing database* (vazio na V1), *Deploy*.
- `CLAUDE.md` (pt-BR): no formato do `MyEnglish/CLAUDE.md`, adaptado: estrutura do `index.html` com os blocos deste app, convenções, tabelas e funções do schema `flashcards`, decisões deste design (seção *Decisões*), versão da `ts-fsrs` escolhida, fluxo de Git com `main`.
- `DESIGN.md` (pt-BR): cópia do `MyEnglish/DESIGN.md` com: marca nova (cartões empilhados no quadrado laranja), abas Estudar/Cartões/Progresso, componentes novos (cartão de estudo, botões de resposta com intervalo, lista de cartões, seletor de tag, prévia de importação, blocos de código) e o token de fonte monoespaçada.

## Plano em fases (o detalhe vai para o plano de implementação)

1. **Base:** arquivos do projeto; teste da `ts-fsrs` no navegador; SQL do schema (o usuário roda no Supabase e acrescenta o schema em *Exposed schemas*); login, abas e menu da conta.
2. **Perfis e cartões:** perfis com opções, arquivar e apagar; editor com Markdown e duplicados; lista com busca e filtros; suspender.
3. **Estudo:** fila do dia, sessão, FSRS, `answer_card`, desfazer, editar/suspender no estudo, atalhos, tela de fim, estudo por tag. *Marco: já dá para estudar.*
4. **Importação:** leitor do formato do Anki, prévia, duplicados, tags. *Marco: cartões entram em lote.*
5. **Progresso e publicação:** aba Progresso; testes em ~375 px e ≥ 960 px; domínio; release 1.0.0.

## Validação

- Sem testes automatizados (como nos outros apps). Servir com `npx serve .` e testar em ~375 px e ≥ 960 px, com o console sem erros. Login local com e-mail e senha.
- Funções puras que valem conferir no console durante o desenvolvimento: `inicioDoDia`, leitor de importação, renderizador de Markdown, `normalizar`/`front_key`, formatação de intervalo.
- Casos a conferir à mão: virada do dia às 4h (estudar às 3h50 conta para o dia anterior); limites de novos e revisões somando sessões do perfil inteiro e por tag; desfazer (um passo) e conferir que o cartão e o histórico voltam ao que eram; tentar `update` direto em colunas do FSRS de `cards` pelo console (tem que ser recusado); resposta com o banco fora (o cartão volta); texto com `<script>`, `&`, aspas e emoji na frente, no verso e na importação; arquivo do `MyEnglish` importado; arquivo com campos entre aspas e quebra de linha; perfil apagado sumindo com notas, cartões e respostas.
- O SQL de conferência no fim do script lista as 5 tabelas com `rls = true` e as policies.

## Fica com quem implementar

- Layout fino das telas novas dentro dos tokens e componentes do `DESIGN.md`.
- Desenho exato do ícone da marca e dos ícones novos.
- Formato exato dos rótulos de intervalo e das mensagens, seguindo o tom do `DESIGN.md`.
- Como a aba Estudar busca as contagens de cada perfil (consultas com `count` ou uma função SQL extra), desde que respeitem as regras da fila.
- Nomes dos blocos `// ---------- nome ----------` no `index.html`.

## Depois da V1 (na ordem proposta)

Áudio de pronúncia (voz do navegador, pelo idioma do perfil), cartão invertido e resposta digitada, treino livre por tag, gráficos em SVG, ações em lote, exportação, imagens (Supabase Storage), PWA e offline, experimentos com Edge Function/Worker/Workers AI (geração de frases), Realtime, otimização dos parâmetros do FSRS, colorir sintaxe.
