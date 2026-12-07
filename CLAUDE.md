# Flashcards

App web pessoal de flashcards com repetição espaçada, no estilo do Anki: perfis (ex.: Inglês, Programação), cartões em Markdown simples com tags, estudo do dia agendado pelo FSRS (do perfil inteiro ou de uma tag) e importação do formato de texto do Anki. Uso pessoal, mobile-first, no celular e no computador com os dados sincronizados.

Segue o mesmo padrão dos apps de treino (`gym`), finanças (`account`) e inglês (`MyEnglish`): mesma stack, mesmas convenções, mesmo design e o mesmo projeto Supabase. **Não há integração com nenhum deles**: cada sistema é independente; as palavras do inglês entram aqui pela importação manual do arquivo.

- **Tudo está em `index.html`**: HTML, CSS e JavaScript (ES module). Não tem build, bundler, `package.json` nem código de servidor.
- **Backend:** Supabase (Auth com e-mail/senha e Google, Postgres com RLS), acessado direto do navegador pelo `supabase-js` v2. **O projeto Supabase é compartilhado** com os outros apps; as tabelas deste app ficam no schema **`flashcards`**.
- **Bibliotecas** (as duas pelo jsDelivr): `@supabase/supabase-js@2` e **`ts-fsrs@6.0.1`** (modelo FSRS-6). Fontes Barlow e Barlow Condensed do Google Fonts.
- **Hospedagem:** Cloudflare Workers servindo arquivos estáticos (`wrangler.jsonc`), domínio `flashcards.julianodrebel.com.br`. O deploy é automático pelo push para o GitHub; nunca é feito da máquina local.
- O **design** está em `DESIGN.md`. Leia antes de qualquer mudança visual.
- Spec e plano da V1: `docs/superpowers/specs/2026-12-07-flashcards-v1-design.md` e `docs/superpowers/plans/2026-12-07-flashcards-v1.md`.

## Comandos

```bash
npx serve .                 # rodar local (ou: python -m http.server 8000)
git switch develop          # base para qualquer trabalho novo
```

- Não existem testes automatizados com framework, lint nem formatter. Para validar, sirva o app localmente e teste no navegador **em largura de celular (~375 px) e em desktop (≥ 960 px)**, com o console sem erros.
- **Autotestes:** abrir com `?testes` na URL (ex.: `http://localhost:3000/?testes`) roda os testes das funções puras e imprime `autotestes: N ok, M falhas` no console. Função pura nova (datas, Markdown, importação, formatação) ganha teste no bloco `// ---------- autotestes ----------`.
- Abrir o `index.html` direto pelo arquivo (`file://`) não funciona, porque o app usa ES modules.
- O login com Google só funciona se a URL estiver em **Supabase → Authentication → URL Configuration** (Redirect URLs). Para testar localmente, entrar com e-mail e senha é mais simples.

## Estrutura do `index.html`

Localize a seção com busca (`grep -n`) e leia só o trecho necessário.

1. **`<head>`**: metas (`theme-color` igual a `--bg`) e fontes.
2. **`<style>`**: tokens em `:root`, depois blocos `/* ---------- nome ---------- */` (campos e botões, login, estrutura do app, diálogos, estudar, sessão de estudo, cartões, importação, progresso) e, no fim, `@media (min-width: 960px)` com o layout de desktop.
3. **Markup**: `#tela-login` e `#tela-app` (com `nav.tabbar`, `.conteudo` e as abas `section.aba#aba-<nome>`: `estudar`, `cartoes`, `progresso`). A aba Estudar tem `#estudar-inicio` (lista de perfis) e `#estudar-sessao` (sessão de estudo, que substitui a lista). Os diálogos `#dialogo-perfil`, `#dialogo-cartao` e `#dialogo-importar` ficam no fim de `#tela-app`.
4. **`<script type="module">`**, blocos `// ---------- nome ----------` nesta ordem: configuração, utilidades, autenticação, abas, perfis (banco), opções do perfil, agendador (FSRS), cartões (banco), editor de cartão, cartões (lista), fila (banco), estudar (início), sessão de estudo, importação, progresso, autotestes.

Código novo vai no bloco correspondente; assunto novo ganha um bloco com o mesmo estilo de marcador.

## Convenções de código

- **Nomes em português**: variáveis, funções, IDs, classes CSS e comentários. As colunas do banco são em inglês.
- Estilo: 2 espaços, aspas simples, ponto e vírgula, `const` por padrão, arrow functions e template strings.
- `$` e `$$` são atalhos de `querySelector` e `querySelectorAll`.
- O estado fica em variáveis `let` no escopo do módulo (`perfis`, `estadoUsuario`, `contagens`, `tagsPorPerfil`, `tagEscolhida`, `todosCartoes`, `filtroCartoes`, `sessao`…). **Toda variável de estado nova entra em `limparEstado()`**, que roda ao sair e ao trocar de usuário.
- **`carregarX()`** busca do Supabase e atualiza o estado. **`desenharX()`** renderiza a partir do estado.
- A renderização é feita com template string e `innerHTML`. **Todo texto passa por `esc()`**. O texto dos cartões passa por **`markdown()`**, que chama `esc()` antes de qualquer marcação. Na lista, a frente aparece com `textoPuro()` + `esc()`.
- Nunca escreva `</script>` literal dentro do `<script>` (nem em string): use `<\/script>`.
- Eventos de listas dinâmicas usam delegação: um listener no container, `e.target.closest(...)` e `data-*`.
- Chamadas ao Supabase (o client já aponta para o schema `flashcards`):
  ```js
  const { data, error } = await supabase.from('tabela').select('...');
  if (error) return aviso(error.message, true);
  ```
- O PostgREST devolve no máximo 1000 linhas: listas que podem crescer usam `buscarTudo(() => consulta)`, que pagina com `.range()`.
- Feedback: `aviso(msg)` / `aviso(msg, true)`. Erros começam com "Não foi possível …". Não use `alert()` nem `confirm()`: ações destrutivas usam `confirmarNoSegundoToque()`. Erros com um diálogo aberto vão para o `.erro-dialogo` dele (o `<dialog>` fica por cima do `#aviso`).
- **Datas:** o dia de estudo vira às 4h (`estadoUsuario.day_starts_at`) no fuso do aparelho: use `inicioDoDia()`, `fimDoDia()` e `diaDeEstudo()`. Para rótulo de dia use `isoLocal()`; **nunca `toISOString()` para obter um dia** (UTC muda o dia à noite no Brasil). Instantes (`Date`) podem ir ao banco em ISO.
- **Não adicione dependências, frameworks, etapas de build nem divida o arquivo** sem combinar antes.
- Interface em **português do Brasil**. O texto dos cartões recebe `lang` com o idioma do perfil, quando houver.

## Banco de dados (Supabase)

Schema **`flashcards`**. O script completo e idempotente está no `README.md` (*Supabase setup*).

| Tabela | Conteúdo |
| --- | --- |
| `profiles` | Um perfil por linha: `name` (único por usuário), `language` (opcional, BCP-47), `new_per_day` (20), `reviews_per_day` (200), `desired_retention` (0.90), `learning_steps` (`{1m,10m}`), `relearning_steps` (`{10m}`), `maximum_interval` (36500), `position`, `archived_at` |
| `notes` | Conteúdo: `profile_id`, `front`, `back` (Markdown simples), `front_key` (frente normalizada por `chaveFrente()`, para duplicados), `tags` (`text[]`, minúsculas) |
| `cards` | Um cartão `forward` por nota na V1. `fsrs` (`jsonb`) é o estado completo da `ts-fsrs` e a fonte da verdade; `state` (0 novo, 1 aprendendo, 2 revisão, 3 reaprendendo), `due`, `reps`, `lapses`, `last_review` são cópias para a fila. `suspended`, `new_order` (ordem dos novos), `profile_id` (cópia da nota, mantida por trigger) |
| `reviews` | Uma linha por resposta: `rating` (1 Errei a 4 Fácil), `state_before`, `card_before` (base do desfazer), `revlog` (da `ts-fsrs`), `reviewed_at`, `duration_ms`, `profile_id` |
| `user_state` | Uma linha por usuário: `day_starts_at` (4, sem tela na V1), `last_profile_id` |

**Funções** (`security definer`, conferem `auth.uid()` em tudo):

- `create_notes(p_profile_id, p_notes jsonb) → integer`: cria notas e seus cartões novos numa transação. Usada pelo editor e pela importação (`criarNotas()`, em lotes de 500).
- `answer_card(p_card_id, p_fsrs, p_state, p_due, p_reps, p_lapses, p_last_review, p_rating, p_revlog, p_duration_ms) → uuid`: grava a resposta e o novo estado do cartão juntos.
- `undo_review(p_review_id)`: só a resposta mais recente do cartão; restaura `card_before` e apaga a resposta.

- **Permissões:** `authenticated` lê tudo que é seu; escreve em `profiles`, `notes` e `user_state`; em `cards` **só a coluna `suspended`**; em `reviews`, nada. Criar cartão, responder e desfazer **só pelas funções**. Nunca dê acesso ao papel `anon`.
- `user_id` tem default `auth.uid()`. **Não envie `user_id` nos inserts.**
- A chave em `index.html` é a *publishable*. **Nunca coloque a chave `service_role` ou secret no código.**
- Em *Exposed schemas*, `flashcards` fica **junto** com `public`, `financas` e `english`. Tirar um deles derruba o app correspondente.
- **Ao mudar o schema:** atualize o script no `README.md`, adicione o SQL de migração em *Upgrading an existing database* dentro de `begin; … commit;` e lembre o usuário de rodar o SQL no Supabase **antes** de publicar o novo `index.html`.

## FSRS (`ts-fsrs`)

- Versão fixa **`6.0.1`**, `DefaultScheduler({ version: 'FSRS-6', desiredRetention, learningSteps, relearningSteps, maximumInterval, enableShortTerm: true, enableFuzz: true })`. Escolhida depois de testar a API em Node (a 6.x é uma reescrita; a reserva, se o `+esm` do jsDelivr falhar, é a `5.4.2`, também FSRS-6, trocando só o bloco "agendador").
- O bloco "agendador" é a **única porta** para a biblioteca: `criarAgendador(perfil)` devolve `{ prever(fsrs, agora), revisar(fsrs, nota, agora) }` e `cartaoNovoFsrs(agora)` cria o estado de um cartão novo. O estado vai ao banco como JSON (`paraJson`/`deJson` convertem as datas).
- Campos do cartão na v6: `state`, `dueAt`, `lastReviewAt`, `reps`, `lapses`, `stability`, `difficulty`, `scheduledDays`, `learningStep`, `cardId`. `camposDoFsrs()` copia `state`, `dueAt`, `reps`, `lapses` e `lastReviewAt` para as colunas.
- Notas: 1 Errei, 2 Difícil, 3 Bom, 4 Fácil (iguais ao `Rating` da biblioteca).

### Decisões

- **Schema próprio (`flashcards`)** no mesmo projeto Supabase dos outros apps pessoais.
- **Sem "Criar conta"** no login: as contas são criadas pelo painel do Supabase.
- **Sem integração com o `MyEnglish`**: o `.txt` no formato do Anki que o prompt do MyEnglish gera é importado à mão.
- **Nota e cartão separados**, como no Anki, para o cartão invertido entrar depois sem migrar dados.
- **Estado do FSRS em `jsonb`**: desacopla o banco da versão da biblioteca; as colunas copiadas servem só para filtrar e ordenar.
- **O banco garante cartão e histórico juntos**: o app não escreve direto em `cards` (fora `suspended`) nem em `reviews`.
- **Dia de estudo começa às 4h**, no fuso do aparelho (estudar às 3h50 conta para o dia anterior). Vale para limites, "hoje" e sequência.
- **Fila do dia** (`montarFila`): cartões em passo curto (`state` 1 e 3) que vencem até o fim do dia, revisões (`state` 2) que vencem até o fim do dia ordenadas por `due` até o limite restante, e novos por `new_order` até o limite restante. Os limites contam as respostas do **perfil inteiro** no dia (`state_before` 0 e 2), mesmo numa sessão por tag. Suspensos ficam fora.
- **Estudo por tag** é só um recorte da fila do dia (o que vence hoje naquela tag). Treino livre (cartões não vencidos) fica para depois.
- **Ordem na sessão:** passo curto já vencido, depois revisões, depois novos; se só sobrarem passos curtos, o que vence em até 20 min aparece antes (como o Anki).
- **A tela muda antes do banco** ao responder; se `answer_card` falhar, o cartão volta à fila com o estado anterior e aparece o aviso.
- **Toque duplo:** os botões de resposta ignoram toques por 300 ms depois de aparecerem ("Mostrar resposta" fica no lugar de "Bom").
- **Desfazer** é de um passo, guardado na memória da sessão; recarregar ou sair perde o desfazer.
- **Respostas pendentes:** enquanto `answer_card` não volta, o cartão fica em `sessao.pendentes` e não aparece de novo (nem por `recarregarFila`); desfazer espera. Se falhar, todas as cópias do cartão saem da fila e ele volta com o estado anterior. Assim o cartão nunca avança duas vezes com uma resposta só.
- **"Mostrar resposta"** também ignora toques por 300 ms depois que o cartão aparece (toque duplo em "Bom" não revela o próximo).
- **Diálogos:** a ação primária é o `type="submit"` (Enter num campo salva); o `submit` do formulário é cancelado e "Cancelar" (`data-fechar`) só fecha.
- **Importação em lotes de 500:** se um lote falha, os anteriores ficam; a prévia é refeita para eles virarem duplicados. Frente ou verso com mais de 10.000 caracteres vira erro de linha (é o limite do banco).
- **Duplicado** = mesma `front_key` no mesmo perfil. O editor avisa e deixa salvar; a importação pula (também repetições dentro do arquivo).
- **Markdown simples** feito à mão (`markdown()`), sem biblioteca e sem colorir sintaxe: negrito, itálico, código em linha, blocos cercados por ``` e quebras de linha. Sem links, listas, títulos ou imagens.
- **Importação:** `#separator` (nome ou caractere; sem cabeçalho, tab se a primeira linha tiver tab, senão vírgula), `#html` (com `true`, `<br>` vira quebra e o resto do HTML some), `#tags`, `#tags column`; outros cabeçalhos são ignorados. Os erros citam a **linha física** do arquivo.
- **Mudar opções do perfil** vale para as próximas respostas; não reagenda cartões.
- **Sincronização:** ao voltar a aba para visível, recarrega as contagens (ou a fila, com uma sessão aberta). Sem Realtime.

## Git e fluxo de trabalho

- `main` é produção. `develop` é integração. Trabalho novo sai de `develop` numa branch de feature (a V1 está em `feature/v1`) e volta por pull request para `develop`.
- Release: merge de `develop` em `main` com a versão como mensagem (`1.0.0`, `1.0.1`…).
- **Push é deploy.** Mudanças de schema precisam estar aplicadas no Supabase antes do push.
- Mensagens de commit em **inglês**, no formato Conventional Commits.
- **Nunca commite `client_secret*.json`** (está no `.gitignore`). `.superpowers/` (rascunhos do fluxo com o Claude) também fica fora.
- Só faça commit, push ou merge quando o usuário pedir.
- Na pasta conectada ao Claude, apagar arquivos precisa de permissão: sem ela, o git deixa arquivos `.lock` em `.git`.

## Documentação

- `README.md` é em **inglês**. Ao criar ou mudar uma funcionalidade, atualize a lista *Features*.
- `DESIGN.md` é a referência visual. Padrão novo (token, componente, regra) é registrado lá.
- Decisões importantes tomadas durante uma tarefa vão para este arquivo.

## Pontos de atenção

- `onAuthStateChange` chama `mostrarTela` dentro de `setTimeout`, como a documentação do Supabase recomenda. Não remova.
- O avatar e o menu da conta ficam só no topo da aba Estudar.
- O diretório de assets é a raiz do repositório. O `.assetsignore` deixa só o `index.html` ir para o site; arquivo novo que não deva ser público precisa estar coberto por ele.
