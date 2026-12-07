# Flashcards V1 — plano de implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** App web pessoal de flashcards (perfis, cartões em Markdown simples com tags, estudo com FSRS por perfil ou por tag, importação do formato de texto do Anki, progresso), no padrão dos apps `MyEnglish`, `gym` e `account`.

**Architecture:** Um único `index.html` (HTML, CSS e ES module) servido pela Cloudflare Workers como asset estático. O navegador fala direto com o Supabase (`supabase-js`, schema `flashcards`) e calcula o agendamento com a `ts-fsrs`. O banco só grava; três funções SQL `security definer` garantem que cartão e histórico mudam juntos.

**Tech Stack:** HTML/CSS/JS sem build, `@supabase/supabase-js@2` e `ts-fsrs` pelo jsDelivr (versão fixa), Supabase (Auth + Postgres com RLS), Cloudflare Workers (`wrangler.jsonc`).

**Spec:** `docs/superpowers/specs/2026-12-07-flashcards-v1-design.md` — leia antes de qualquer tarefa; as regras de fila, importação, Markdown, duplicados e permissões estão lá e não são repetidas aqui.

**Referência:** `C:\Fontes\MyEnglish` (`index.html`, `CLAUDE.md`, `DESIGN.md`, `README.md`, `wrangler.jsonc`, `.assetsignore`, `.gitignore`). Copiar dele o que for igual; não ler o `index.html` inteiro (use `grep -n` nos marcadores `// ---------- nome ----------` e `/* ---------- nome ---------- */`).

## Global Constraints

- Tudo em `index.html`. Sem `package.json`, build, bundler, framework ou arquivo JS/CSS separado.
- Únicas bibliotecas: `https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm` e a `ts-fsrs` com versão fixa decidida na Task 1 (`6.0.1` preferida, `5.4.2` reserva), modelo FSRS-6.
- Supabase: `SUPABASE_URL = 'https://aqymnknfwjiyhqzwyuas.supabase.co'`, a mesma chave *publishable* do `MyEnglish`, `SCHEMA = 'flashcards'`. Nunca chave `service_role`. Nada para `anon`. O app nunca envia `user_id`.
- `authenticated` escreve em `cards` só a coluna `suspended`; em `reviews` não escreve. Criar notas, responder e desfazer só por `flashcards.create_notes`, `flashcards.answer_card`, `flashcards.undo_review`.
- Convenções do `MyEnglish/CLAUDE.md`: nomes em português (colunas do banco em inglês), `carregarX()` busca e `desenharX()` renderiza, estado em `let` no módulo, `innerHTML` com template string e **todo texto por `esc()`** (o texto dos cartões por `markdown()`, que chama `esc()` primeiro), delegação de eventos com `data-*`, `aviso(msg)`/`aviso(msg, true)`, erros começam com "Não foi possível …", nada de `alert()`.
- Dias: `isoLocal()` para rótulo de dia; nunca `toISOString()` para obter um dia. Instantes (`Date`) podem ir ao banco em ISO.
- Design do `MyEnglish/DESIGN.md`: tokens em `:root` (sem hex novo fora deles), tema escuro, laranja = fazer agora, verde = feito, um breakpoint `min-width: 960px`, alvos ≥ 44 px, inputs ≥ 16 px, ícones SVG pelo helper `svg()`.
- Interface em pt-BR; `README.md` em inglês; commits em inglês (Conventional Commits).
- Git: produção = `main`; integração = `develop` (criar a partir de `main`); trabalho em `feature/v1`. **Commit só se o usuário autorizou; push nunca sem pedido explícito** (push é deploy).
- Sem testes automatizados no projeto. Verificação: (1) autotestes das funções puras, que rodam no console quando a URL tem `?testes` (bloco `// ---------- autotestes ----------`, só `console.assert` e um resumo `console.info('autotestes: N ok, M falhas')`; não roda sem o parâmetro); (2) teste manual com `npx serve .` em ~375 px e ≥ 960 px, console sem erros.
- SQL novo vai no script idempotente do `README.md`; o usuário roda no SQL Editor do Supabase **antes** de qualquer push que dependa dele.

## Review Focus

1. **Virada do dia e fuso:** às 3h50 a resposta conta para o dia anterior; às 23h30 (UTC já é o dia seguinte) conta para hoje. Limites e sequência não podem pular nem contar em dobro. Coberto na Task 3, Step 1 (autotestes de `inicioDoDia`) e na Task 6, Step 4.
2. **Texto hostil nos cartões:** `<script>alert(1)</script>`, `&amp;`, aspas, emoji, crase sem par e ```` ``` ```` sem fechamento, na frente, no verso e via importação, aparecem como texto e nunca executam. Coberto na Task 3, Step 1, e na Task 8, Step 4.
3. **Toque duplo no estudo:** "Mostrar resposta" fica no lugar dos botões de resposta; um toque duplo não pode responder "Bom" sem querer. Os botões de resposta ignoram toques por 300 ms depois de aparecerem. Coberto na Task 7, Step 4.
4. **Banco recusa a resposta** (rede caindo por um instante): o cartão volta à fila com o estado anterior, aparece o aviso e não fica resposta duplicada nem cartão avançado sem histórico. Coberto na Task 7, Step 4.
5. **Troca de usuário:** depois de sair e entrar com outra conta, nada do usuário anterior (perfis, fila, desfazer, filtros) aparece. Coberto na Task 1, Step 5, e na Task 7, Step 4.

---

### Task 1: Esqueleto do projeto e teste da `ts-fsrs`

**Files:**
- Create: `index.html`, `wrangler.jsonc`, `.assetsignore`, `.gitignore`, `CLAUDE.md`, `DESIGN.md`
- Modify: `README.md` (hoje só tem o título)

**Interfaces:**
- Produces:
  - em `index.html`: `$`, `$$`, `supabase` (client no schema `flashcards`), `esc`, `isoLocal`, `hoje`, `normalizar`, `svg`, `ICONE`, `aviso(msg, erro = false)` — mesmas assinaturas do `MyEnglish`;
  - `let usuario = null`, `mostrarTela(sessao)` e `limparEstado()` (zera todo estado de módulo; as tarefas seguintes acrescentam suas variáveis nela);
  - abas `section.aba#aba-estudar`, `#aba-cartoes`, `#aba-progresso`, com `abrirAba(nome: 'estudar'|'cartoes'|'progresso')`;
  - `const FSRS_VERSAO` (string da versão fixada) e o `import` da `ts-fsrs`.

- [ ] **Step 1: Branches**

Run: `git switch -c develop && git switch -c feature/v1`
Expected: `Switched to a new branch 'feature/v1'`. Se o git falhar com "Operation not permitted" ou deixar arquivos `.lock`, pedir permissão de exclusão para a pasta `MyFlashcards` e repetir.

- [ ] **Step 2: Teste da `ts-fsrs` no navegador**

Num `index.html` provisório, importar `https://cdn.jsdelivr.net/npm/ts-fsrs@6.0.1/+esm`, criar o agendador com `version: 'FSRS-6'`, `desiredRetention: 0.9`, `learningSteps: ['1m','10m']`, `relearningSteps: ['10m']`, `maximumInterval: 36500`, `enableShortTerm: true`, `enableFuzz: true`, criar um cartão novo, chamar a prévia e responder "Bom" duas vezes, logando os cartões.
Expected: import sem erro; prévia com 4 resultados; após "Bom" no cartão novo, `due` ≈ agora + 10 min; o cartão sobrevive a `JSON.parse(JSON.stringify(card))` + reconversão das datas e continua aceito pela biblioteca. Se algo falhar, repetir com `ts-fsrs@5.4.2` (`fsrs(generatorParameters({...}))`, `repeat`, `next`). Registrar a versão escolhida e os nomes reais dos campos do cartão (`state`, `due`, `reps`, `lapses`, `last_review`) no `CLAUDE.md`.

- [ ] **Step 3: Arquivos de projeto**

- `wrangler.jsonc`: como o do `MyEnglish`, com `"name": "flashcards"`, rota `flashcards.julianodrebel.com.br` e `compatibility_date` de hoje.
- `.assetsignore` e `.gitignore`: cópias do `MyEnglish`.
- `DESIGN.md`: cópia do `MyEnglish/DESIGN.md` com título "Design — Flashcards", abas Estudar/Cartões/Progresso na tabela de layout, marca "cartões empilhados no quadrado laranja" e o token `--fonte-mono: ui-monospace, SFMono-Regular, Consolas, monospace`. Componentes novos são registrados nas tarefas que os criam.
- `CLAUDE.md`: no formato do `MyEnglish/CLAUDE.md`, com stack, comandos, estrutura do `index.html` (blocos deste app), convenções, banco (preenchido na Task 2), as decisões do spec, a versão da `ts-fsrs` e o Git com `main`.
- `README.md`: título "Flashcards", descrição, *Features* (vazia por enquanto), *Running locally*, *Deploy*.

- [ ] **Step 4: `index.html` base**

A partir do `MyEnglish`: `<head>` (metas, fontes), `<style>` com `:root` e os blocos "campos e botões", "login", "estrutura do app" e "desktop"; `#tela-login` igual (sem "Criar conta"); `#tela-app` com `nav.tabbar` de 3 abas (ícones novos) e as 3 seções vazias com `.pagina-topo`; avatar e menu da conta (e-mail e Sair, sem "Sobre mim") no topo da aba Estudar; `#aviso`; blocos JS "configuração", "utilidades", "autenticação" (com o `setTimeout` em `onAuthStateChange`), "abas" e "autotestes".

- [ ] **Step 5: Verificar**

Run: `npx serve .` e abrir `http://localhost:3000` em ~375 px e ≥ 960 px.
Expected: login com e-mail e senha funciona; as 3 abas trocam; sair e entrar com outra conta chama `limparEstado()`; console sem erros; `?testes` imprime `autotestes: 0 ok, 0 falhas`.

- [ ] **Step 6: Commit (se autorizado)**

```bash
git add .
git commit -m "feat: scaffold Flashcards app with auth and tabs"
```

---

### Task 2: Schema `flashcards` no Supabase

**Files:**
- Modify: `README.md` (seção *Supabase setup* com o script completo)
- Modify: `CLAUDE.md` (seção "Banco de dados")

**Interfaces:**
- Produces (exatamente como no spec, seção "Banco"):
  - tabelas `flashcards.profiles`, `notes`, `cards`, `reviews`, `user_state` com colunas, defaults, checks, índices, grants e policies do spec;
  - trigger `updated_at` em `notes` e `user_state`; trigger `security definer` que copia `notes.profile_id` para `cards.profile_id`;
  - `flashcards.create_notes(p_profile_id uuid, p_notes jsonb) returns integer` — cada item: `{front, back, front_key, tags, new_order, fsrs, due}`;
  - `flashcards.answer_card(p_card_id uuid, p_fsrs jsonb, p_state smallint, p_due timestamptz, p_reps integer, p_lapses integer, p_last_review timestamptz, p_rating smallint, p_revlog jsonb, p_duration_ms integer) returns uuid`;
  - `flashcards.undo_review(p_review_id uuid) returns void`.

- [ ] **Step 1: Escrever o script**

Idempotente (`create … if not exists`, `drop policy if exists`, `create or replace function`), no estilo do script do `MyEnglish`. As três funções: `language plpgsql security definer set search_path = ''`, nomes totalmente qualificados, erro (`raise exception`) se `auth.uid()` for nulo ou se perfil/cartão/resposta não for do usuário; `answer_card` faz `select … for update` antes de gravar `card_before`; `undo_review` só aceita a resposta mais recente do cartão (`reviewed_at` máximo). `revoke execute … from public, anon; grant execute … to authenticated`. Fim do script: as consultas de conferência (tabelas com `rls`, policies, grants de coluna de `cards`).

- [ ] **Step 2: Usuário roda o script**

Pedir ao usuário: rodar no SQL Editor; adicionar `flashcards` em *Exposed schemas* junto de `public`, `financas` e `english`; adicionar `https://flashcards.julianodrebel.com.br` (e a URL local, se quiser Google) em *Redirect URLs*.
Expected: a conferência lista 5 tabelas com `rls = true`.

- [ ] **Step 3: Conferir permissões pelo app** (console do navegador, logado, com um perfil criado à mão por `supabase.from('profiles').insert({ name: 'Teste' })`)

```js
await supabase.from('cards').update({ due: new Date().toISOString() }).eq('profile_id', ID) // error (permission denied)
await supabase.from('reviews').insert({ card_id: ID, rating: 3 })                         // error (permission denied)
await supabase.rpc('create_notes', { p_profile_id: ID, p_notes: [{ front: 'a', back: 'b', front_key: 'a', tags: [], new_order: 1, fsrs: {}, due: new Date().toISOString() }] }) // data === 1
await supabase.rpc('create_notes', { p_profile_id: '00000000-0000-0000-0000-000000000000', p_notes: [] }) // error
```
Expected: exatamente os resultados comentados. Apagar o perfil de teste depois (a cascata remove a nota e o cartão).

- [ ] **Step 4: Commit (se autorizado)**

```bash
git add README.md CLAUDE.md
git commit -m "feat: add flashcards schema, RLS and SQL functions"
```

---

### Task 3: Funções puras com autotestes

**Files:**
- Modify: `index.html` — blocos "utilidades" e "autotestes"

**Interfaces:**
- Produces:
  - `inicioDoDia(agora: Date, horaVirada = 4): Date` e `fimDoDia(agora: Date, horaVirada = 4): Date`;
  - `diaDeEstudo(instante: Date, horaVirada = 4): string` — `isoLocal` do dia de estudo a que o instante pertence;
  - `chaveFrente(texto: string): string` — regra de *Duplicados* do spec;
  - `markdown(texto: string): string` — HTML seguro, regras de *Markdown simples* do spec;
  - `fmtIntervalo(de: Date, ate: Date): string`;
  - `lerPassos(texto: string): string[] | null` — `'1m 10m'` → `['1m','10m']`; inválido → `null`.

- [ ] **Step 1: Escrever os autotestes**

```js
const d = (s) => new Date(s); // horário local
igual(isoLocal(inicioDoDia(d('2026-12-07T03:50'))), '2026-12-06');
igual(inicioDoDia(d('2026-12-07T03:50')).getHours(), 4);
igual(isoLocal(inicioDoDia(d('2026-12-07T04:00'))), '2026-12-07');
igual(fimDoDia(d('2026-12-07T23:30')) - inicioDoDia(d('2026-12-07T23:30')), 864e5);
igual(diaDeEstudo(d('2026-12-07T23:30')), '2026-12-07');
igual(diaDeEstudo(d('2026-12-08T02:00')), '2026-12-07');
igual(chaveFrente('  Café   **com** `Leite` '), 'cafe com leite');
igual(markdown('<script>x</script>'), '&lt;script&gt;x&lt;/script&gt;');
igual(markdown('a **b** *c* `<d>`'), 'a <strong>b</strong> <em>c</em> <code>&lt;d&gt;</code>');
igual(markdown('```js\nif (a) {\n  b();\n}\n```'), '<pre><code>if (a) {\n  b();\n}</code></pre>');
igual(markdown('```\n**não**\n```'), '<pre><code>**não**</code></pre>');
igual(markdown('a\nb'), 'a<br>b');
igual(markdown('crase ` solta'), 'crase ` solta');
igual(markdown('```\nsem fim'), '```<br>sem fim');
igual(fmtIntervalo(d('2026-12-07T10:00'), d('2026-12-07T10:00:30')), '<1 min');
igual(fmtIntervalo(d('2026-12-07T10:00'), d('2026-12-07T10:10')), '10 min');
igual(fmtIntervalo(d('2026-12-07T10:00'), d('2026-12-07T13:00')), '3 h');
igual(fmtIntervalo(d('2026-12-07T10:00'), d('2026-12-10T10:00')), '3 d');
igual(fmtIntervalo(d('2026-12-07T10:00'), d('2027-02-07T10:00')), '2 m');
igual(fmtIntervalo(d('2026-12-07T10:00'), d('2028-03-07T10:00')), '1,2 a');
igualJson(lerPassos(' 1m  10m '), ['1m', '10m']);
igual(lerPassos('1x'), null);
igualJson(lerPassos(''), []);
```
`igual(a, b)` e `igualJson(a, b)` são helpers do próprio bloco (contam ok/falha e logam a falha com os valores).

- [ ] **Step 2: Rodar e ver falhar**

Run: abrir `http://localhost:3000/?testes`
Expected: falhas por funções não definidas.

- [ ] **Step 3: Implementar as funções**

`fmtIntervalo`: < 1 min → `<1 min`; < 1 h → minutos; < 1 d → horas; < 30 d → dias; < 365 d → meses (dias/30, arredondado); senão anos com uma casa e vírgula (`1,2 a`). `markdown`: `esc()` no texto todo, separar blocos cercados por ```` ``` ```` fechados (linha da linguagem descartada), aplicar inline e `<br>` só fora deles.

- [ ] **Step 4: Rodar e ver passar**

Run: `http://localhost:3000/?testes`
Expected: `autotestes: 23 ok, 0 falhas`.

- [ ] **Step 5: Commit (se autorizado)**

```bash
git add index.html
git commit -m "feat: add study-day, markdown and interval helpers with self-tests"
```

---

### Task 4: Perfis

**Files:**
- Modify: `index.html` — blocos novos "perfis (banco)" e "estudar"; CSS do bloco "estudar"; `<dialog id="dialogo-perfil">`
- Modify: `DESIGN.md` (card de perfil, diálogo de opções)

**Interfaces:**
- Consumes: Task 1 (`supabase`, `aviso`, `abrirAba`, `limparEstado`), Task 3 (`lerPassos`).
- Produces:
  - `let perfis = []` (linhas de `profiles`, ordenadas por `position`, `name`) e `let estadoUsuario = { day_starts_at: 4, last_profile_id: null }`;
  - `carregarPerfis(): Promise<void>`, `carregarEstadoUsuario(): Promise<void>`, `salvarPerfil(dados: object, id?: string): Promise<boolean>`, `arquivarPerfil(id, arquivar: boolean)`, `apagarPerfil(id)`;
  - `desenharEstudar()` — desenha os cards de perfil; os números de cada perfil vêm de `contagensDoPerfil` (Task 6) e, até lá, aparecem como `–`;
  - `abrirDialogoPerfil(id?: string)`.

- [ ] **Step 1: Teste manual que falha**

Expected depois da tarefa (anotar e conferir no Step 3): criar "Inglês" com idioma `en-US`; criar outro "Inglês" → erro no diálogo "Já existe um perfil com esse nome."; salvar retenção 60 → erro "Retenção deve ficar entre 70% e 99%."; passos `1x` → erro "Passos no formato 1m 10m 1h 1d."; arquivar some da lista e aparece em "Arquivados"; apagar pede confirmação com o total de cartões e remove.

- [ ] **Step 2: Implementar**

Diálogo no padrão `.dialogo` do `MyEnglish` (erros em `.erro-dialogo`, Esc/Cancelar fecham sem salvar). Retenção na tela em % (70–99), gravada como fração. Nome duplicado: tratar o erro `23505` do Postgres com a mensagem acima. Tela vazia (sem perfis): `.vazio` com "Crie seu primeiro perfil" e o botão.

- [ ] **Step 3: Verificar**

Run: `npx serve .`, ~375 px e ≥ 960 px.
Expected: todos os casos do Step 1; recarregar a página mantém os perfis; console sem erros.

- [ ] **Step 4: Commit (se autorizado)**

```bash
git add index.html DESIGN.md
git commit -m "feat: add profiles with study options"
```

---

### Task 5: Cartões — editor e lista

**Files:**
- Modify: `index.html` — blocos "cartões (banco)" e "cartões"; `<dialog id="dialogo-cartao">`; CSS
- Modify: `DESIGN.md` (lista de cartões, editor, blocos de código com `--fonte-mono`)

**Interfaces:**
- Consumes: Task 1 (`ts-fsrs` import), Task 3 (`chaveFrente`, `markdown`), Task 4 (`perfis`).
- Produces:
  - `cartaoNovoFsrs(agora: Date): object` — cartão vazio da `ts-fsrs` em forma JSON (datas ISO);
  - `criarNotas(perfilId: string, itens: {front: string, back: string, tags: string[]}[]): Promise<number>` — monta `front_key`, `new_order = Date.now() * 1000 + i`, `fsrs` e `due` e chama `create_notes` em lotes de 500; devolve o total criado;
  - `existeFrente(perfilId: string, chave: string, excetoNotaId?: string): Promise<boolean>`;
  - `salvarNota(notaId: string, dados: {profile_id, front, back, tags}): Promise<boolean>` (update em `notes`, recalcula `front_key`);
  - `suspenderCartao(cartaoId: string, suspenso: boolean): Promise<boolean>`; `apagarNota(notaId: string): Promise<boolean>`;
  - `abrirEditor(notaId?: string, aoSalvar?: () => void)`;
  - `let filtroCartoes = { busca: '', perfil: null, tag: null, estado: null }`; `carregarCartoes()`, `desenharCartoes()`.

- [ ] **Step 1: Teste manual que falha**

Expected depois da tarefa: criar cartão com frente `**map()**` e verso com um bloco ```` ```js ```` de 3 linhas indentadas → na lista e no editor reaberto, o código aparece em monoespaçado com o recuo; criar outro com frente `MAP()` → aviso de duplicado ao sair do campo, mas salva; tags `Semana-3  rotina` viram `semana-3 rotina`; filtro "muitos erros" vazio; suspender mostra o estado "suspenso"; busca `cafe` acha "Café"; frente `<script>alert(1)</script>` aparece como texto.

- [ ] **Step 2: Implementar**

A lista carrega `cards` com `notes!inner(id, front, back, tags, profile_id)` dos perfis ativos e filtra no cliente (busca por `normalizar` em frente e verso). Filtro de estado: `novo` (0), `aprendendo` (1 ou 3), `revisao` (2), `suspenso`, `muitos-erros` (`lapses >= 8`). Na lista, mostrar a frente sem Markdown (texto puro, uma linha, reticências).

- [ ] **Step 3: Verificar**

Run: `npx serve .`, ~375 px e ≥ 960 px.
Expected: todos os casos do Step 1; trocar o perfil de uma nota no editor faz o cartão aparecer no filtro do novo perfil.

- [ ] **Step 4: Commit (se autorizado)**

```bash
git add index.html DESIGN.md
git commit -m "feat: add card editor and card list with search and filters"
```

---

### Task 6: Fila do dia e contagens

**Files:**
- Modify: `index.html` — bloco novo "fila (banco)"; seletor de tag na aba Estudar

**Interfaces:**
- Consumes: Task 3 (`inicioDoDia`, `fimDoDia`), Task 4 (`perfis`, `estadoUsuario`, `desenharEstudar`).
- Produces:
  - `usoDoDia(perfilId: string): Promise<{novos: number, revisoes: number}>` — respostas do perfil desde `inicioDoDia` com `state_before` 0 e 2;
  - `montarFila(perfilId: string, tag: string | null): Promise<ItemFila[]>`, onde `ItemFila = { card: linha de cards, note: {id, front, back, tags} }`, já ordenada e limitada pelas regras de *Fila de uma sessão* do spec;
  - `contagensDoPerfil(perfilId: string, tag: string | null): Promise<{novos: number, aprendendo: number, revisar: number}>` — os números da fila de `montarFila`;
  - `tagsDoPerfil(perfilId: string): Promise<string[]>`.

- [ ] **Step 1: Teste manual que falha** (perfil de teste com `new_per_day = 3`, 5 cartões novos, 2 com a tag `x`)

Expected depois da tarefa: o card do perfil mostra `3 novos`; com a tag `x`, `2 novos`; os números respeitam o limite somando o que já foi estudado hoje em qualquer sessão do perfil.

- [ ] **Step 2: Implementar**

Três consultas a `cards` com `notes!inner(...)`: aprendendo (`state in (1,3)`, `due < fimDoDia`), revisões (`state = 2`, `due < fimDoDia`, `order due`, `limit` restantes), novos (`state = 0`, `order new_order`, `limit` restantes); sempre `suspended = false`; com tag, `.contains('notes.tags', [tag])`. O seletor de tag fica no card do perfil ("Todas as tags" + `tagsDoPerfil`) e a escolha vai junto ao abrir a sessão.

- [ ] **Step 3: Verificar no console**

```js
await contagensDoPerfil(ID, null) // { novos: 3, aprendendo: 0, revisar: 0 }
await contagensDoPerfil(ID, 'x')  // { novos: 2, aprendendo: 0, revisar: 0 }
```

- [ ] **Step 4: Verificar a virada do dia** (Review Focus 1)

Com o relógio do sistema às 3h50, responder um cartão novo (após a Task 7) e conferir que, às 4h01, `usoDoDia` volta a `{ novos: 0, revisoes: 0 }`. Se mexer no relógio não for possível, chamar `usoDoDia` com `inicioDoDia` calculado a partir de datas fixas no console.

- [ ] **Step 5: Commit (se autorizado)**

```bash
git add index.html
git commit -m "feat: build daily queue and counts per profile and tag"
```

---

### Task 7: Sessão de estudo

**Files:**
- Modify: `index.html` — blocos novos "agendador" e "sessão"; tela da sessão (dentro de `#aba-estudar`, substituindo a lista enquanto estuda); CSS
- Modify: `DESIGN.md` (cartão de estudo, botões de resposta com intervalo, tela "Pronto por hoje")

**Interfaces:**
- Consumes: Task 3 (`markdown`, `fmtIntervalo`), Task 5 (`abrirEditor`, `suspenderCartao`), Task 6 (`montarFila`, `contagensDoPerfil`).
- Produces:
  - `criarAgendador(perfil): Promise<Agendador>`, com `Agendador.prever(fsrsJson, agora: Date) → {1|2|3|4: {fsrs: object, revlog: object}}` e `Agendador.revisar(fsrsJson, nota: 1|2|3|4, agora: Date) → {fsrs, revlog}` — única porta para a `ts-fsrs` (a API escolhida na Task 1 fica escondida aqui), com conversão de datas ISO ↔ `Date`;
  - `iniciarSessao(perfilId: string, tag: string | null)`, `mostrarResposta()`, `responder(nota: 1|2|3|4)`, `desfazer()`, `encerrarSessao()`;
  - `let sessao = null` (`{ perfilId, tag, fila, atual, mostrouEm, ultimaResposta: { reviewId, item } | null, estudados }`), zerado em `limparEstado()`.

- [ ] **Step 1: Teste manual que falha**

Expected depois da tarefa, num perfil com 3 novos: "Estudar" abre a frente; espaço mostra o verso e os 4 botões com intervalos (no cartão novo: `1 min`, `6 min`, `10 min`, dias no Fácil); `3` responde "Bom" e o cartão volta à fila em 10 min; com só cartões em passo curto a ≤ 20 min, o próximo aparece antes; `Ctrl+Z` devolve o último cartão e o histórico perde a linha; editar pelo menu ⋯ redesenha o cartão; suspender pula para o próximo; no fim, "Pronto por hoje" com o total estudado e quantos vencem amanhã; o idioma do perfil vira `lang` no texto.

- [ ] **Step 2: Implementar**

`responder`: calcula com `revisar`, avança a tela já (próximo item), chama `answer_card` com os campos copiados do cartão novo e `duration_ms = min(agora − mostrouEm, 600000)`; guarda `ultimaResposta`. Item com `due` ainda hoje reentra na fila na posição pelo `due`. `desfazer`: `undo_review(ultimaResposta.reviewId)`, recoloca o item no topo, `ultimaResposta = null`. Atalhos só com a sessão visível, sem diálogo aberto e sem foco em campo. `iniciarSessao` grava `user_state.last_profile_id` (upsert só dessa coluna) e passa `estadoUsuario.day_starts_at` para `inicioDoDia`/`fimDoDia`.

- [ ] **Step 3: Verificar**

Run: `npx serve .`, ~375 px e ≥ 960 px.
Expected: todos os casos do Step 1; `select rating, state_before from flashcards.reviews order by reviewed_at desc limit 3` mostra as respostas certas; console sem erros.

- [ ] **Step 4: Casos de borda** (Review Focus 3, 4 e 5)

- Toque duplo rápido em "Mostrar resposta" no celular → só revela, não responde.
- DevTools → Network → Offline, responder → aviso "Não foi possível salvar a resposta: …", o cartão volta à fila com o intervalo antigo; voltar online e responder → uma linha só em `reviews`.
- Sair no meio da sessão e entrar com outra conta → aba Estudar sem a sessão nem o desfazer anterior.

- [ ] **Step 5: Commit (se autorizado)**

```bash
git add index.html DESIGN.md
git commit -m "feat: add study session with FSRS, undo and shortcuts"
```

---

### Task 8: Importação do formato de texto do Anki

**Files:**
- Modify: `index.html` — blocos "importação" e "autotestes"; `<dialog id="dialogo-importar">`
- Modify: `DESIGN.md` (prévia de importação)

**Interfaces:**
- Consumes: Task 3 (`chaveFrente`), Task 5 (`criarNotas`, `existeFrente` ou uma consulta das `front_key` do perfil).
- Produces:
  - `lerArquivoAnki(texto: string): { itens: {front, back, tags, linha}[], erros: {linha: number, motivo: string}[] }` — regras de *Importação* do spec;
  - `abrirImportar()`.

- [ ] **Step 1: Autotestes**

```js
const a = lerArquivoAnki('#separator:tab\n#html:false\n#tags:english semana-3 rotina\ngrab\tI grab a coffee.\nrun late\tI run late.');
igual(a.itens.length, 2); igualJson(a.itens[0].tags, ['english', 'semana-3', 'rotina']); igual(a.itens[1].front, 'run late');
const b = lerArquivoAnki('#separator:Comma\n"a, b","linha 1\nlinha ""2"""\nsó um campo');
igual(b.itens[0].front, 'a, b'); igual(b.itens[0].back, 'linha 1\nlinha "2"'); igual(b.erros[0].linha, 3);
const c = lerArquivoAnki('#separator:tab\n#html:true\nx\tum<br>dois &amp; <b>três</b>');
igual(c.itens[0].back, 'um\ndois & três');
const e = lerArquivoAnki('#separator:tab\n#tags column:3\nx\ty\tA b');
igualJson(e.itens[0].tags, ['a', 'b']);
igual(lerArquivoAnki('x\ty').itens[0].back, 'y');
igual(lerArquivoAnki('#separator:tab\n\n\nx\t').erros[0].motivo, 'Frente ou verso vazio');
```

- [ ] **Step 2: Rodar e ver falhar**

Run: `http://localhost:3000/?testes`
Expected: falhas de `lerArquivoAnki` não definida.

- [ ] **Step 3: Implementar `lerArquivoAnki` e o diálogo**

Diálogo: perfil de destino, `<input type="file" accept=".txt,.csv,text/plain">` ou textarea, prévia ("N novos · M duplicados (pulados) · K com erro", erros listados com "Linha L: motivo"), botão primário "Importar N cartões" desabilitado com N = 0. Duplicados: contra as `front_key` do perfil e dentro do arquivo (fica a primeira). Sucesso: `aviso('N cartões importados!')` e recarregar contagens e lista.

- [ ] **Step 4: Verificar**

Run: `?testes` → `0 falhas`; importar um arquivo gerado pelo prompt do `MyEnglish` e um arquivo com `<script>alert(1)</script>` na frente (Review Focus 2).
Expected: 12 cartões novos na ordem do arquivo com as 3 tags; reimportar o mesmo arquivo → "0 novos · 12 duplicados"; o `<script>` aparece como texto na lista e no estudo.

- [ ] **Step 5: Commit (se autorizado)**

```bash
git add index.html DESIGN.md
git commit -m "feat: import cards from Anki text files"
```

---

### Task 9: Progresso, sincronização e fechamento da V1

**Files:**
- Modify: `index.html` — blocos "progresso (banco)" e "progresso"; listener `visibilitychange`
- Modify: `README.md` (*Features*), `CLAUDE.md` (*Decisões* finais), `DESIGN.md` (aba Progresso)

**Interfaces:**
- Consumes: Task 3 (`inicioDoDia`, `diaDeEstudo`), Task 4 (`perfis`), Task 6 (`contagensDoPerfil`).
- Produces: `sequencia(diasComResposta: Set<string>, hojeEstudo: string): number` (pura), `carregarProgresso()`, `desenharProgresso()`.

- [ ] **Step 1: Autotestes de `sequencia`**

```js
igual(sequencia(new Set(['2026-12-05', '2026-12-06', '2026-12-07']), '2026-12-07'), 3);
igual(sequencia(new Set(['2026-12-05', '2026-12-06']), '2026-12-07'), 2); // termina ontem
igual(sequencia(new Set(['2026-12-04', '2026-12-06']), '2026-12-07'), 1);
igual(sequencia(new Set(['2026-12-05']), '2026-12-07'), 0);
```

- [ ] **Step 2: Implementar**

Aba Progresso: `.resumo` com "Estudados hoje", "Sem erro hoje" (% de respostas ≠ 1 desde `inicioDoDia`, `–` sem respostas), "Sequência" (dias de estudo com ≥ 1 resposta, terminando hoje ou ontem, pelo `diaDeEstudo` de `reviewed_at`), e por perfil ativo uma linha com novos, aprendendo, revisão e suspensos. `visibilitychange` para visível: recarregar contagens da aba Estudar e, com sessão aberta, a fila (mantendo o cartão atual).

- [ ] **Step 3: Verificar**

Run: `?testes` → `0 falhas`; `npx serve .` em ~375 px e ≥ 960 px; estudar no celular (mesma rede, `http://IP:3000`) e voltar à aba no computador.
Expected: números batem com as respostas; a aba do computador atualiza ao voltar a ficar visível; console sem erros.

- [ ] **Step 4: Documentação final**

`README.md` *Features* com o que a V1 faz; `CLAUDE.md` com decisões tomadas durante a implementação; `DESIGN.md` com os componentes que faltarem e o checklist de mudanças visuais revisado.

- [ ] **Step 5: Commit e release (se autorizado)**

```bash
git add index.html README.md CLAUDE.md DESIGN.md
git commit -m "feat: add progress tab and refresh on visibility"
```
Release, só com pedido do usuário e depois do SQL aplicado: PR de `feature/v1` para `develop`, merge de `develop` em `main` com a mensagem `1.0.0`, push (dispara a Cloudflare), conferir `https://flashcards.julianodrebel.com.br`.
