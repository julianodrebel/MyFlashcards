# Design — Flashcards

Referência visual do app. O design é o mesmo dos apps de treino (`gym`), finanças (`account`) e inglês (`MyEnglish`): mesmos tokens, fontes e componentes, para todos parecerem da mesma família. Todo o CSS está no `<style>` de `index.html`, e os tokens ficam em `:root`. Qualquer mudança de layout deve seguir este documento. Se surgir um padrão novo, atualize-o aqui.

## Princípios

1. **Feito para a hora do estudo.** Abrir, ver quantos cartões vencem hoje, estudar. Poucas decisões por tela.
2. **Mobile-first.** O layout base é o do celular. O desktop é uma adaptação dentro de um único breakpoint (`min-width: 960px`).
3. **Tema escuro, sempre.** Não existe tema claro (`color-scheme: dark`). Não crie variações claras.
4. **Uma ação principal por tela.** Ela usa o laranja de destaque ("Estudar", "Mostrar resposta", "Bom"). O resto é neutro.
5. **Os números são os protagonistas.** Contagens (novos, aprendendo, a revisar), intervalos e porcentagens usam a fonte condensada e algarismos tabulares.

## Cores

Use sempre as variáveis. **Não escreva hex novo no CSS.** Se faltar uma cor, crie um token em `:root`. Os tokens são os mesmos do `account`:

| Grupo | Tokens |
| --- | --- |
| Superfícies | `--bg` `#0E0F11`, `--superficie` `#17191C`, `--superficie-2` `#202328`, `--nav` `#141619`, `--lateral` `#111316` |
| Bordas | `--borda-suave` `#22252A`, `--borda` `#2A2E34`, `--borda-forte` `#3A3F47`, `--lateral-borda` `#1E2125` |
| Texto | `--texto` `#F2F3F5`, `--texto-2` `#C9CDD3`, `--suave` `#9BA1AA`, `--apagado` `#6B717A` |
| Destaque | `--destaque` `#FF6A3D`, `--destaque-hover` `#FF7D55`, `--destaque-tinta` `#1B0D06`, `--destaque-fundo` `#2A1A13` |
| Semânticas | `--ok` `#4CC38A`, `--ok-fundo`, `--desce` `#FF8A63`, `--erro` `#E5484D` |
| Véu | `--veu` `rgba(0, 0, 0, .6)`: fundo atrás de diálogo modal (`::backdrop`) |

**Regra:** laranja indica o que fazer agora ("Estudar", "Mostrar resposta", a resposta "Bom"), verde indica o que já foi feito (perfil em dia, fim da sessão). `--desce` marca o que pede atenção sem ser erro ("Errei", cartão suspenso, aviso de duplicado). Não troque esses papéis.

## Tipografia

| Token | Fonte | Uso |
| --- | --- | --- |
| `--fonte` | Barlow 400–700 | Texto corrido, labels, botões comuns |
| `--fonte-titulo` | Barlow Condensed 500–700 | Títulos, botão primário, **todos os números** |
| `--fonte-mono` | `ui-monospace, SFMono-Regular, Consolas, "Liberation Mono", monospace` | Código nos cartões (em linha e blocos) |

A base é `16px / 1.45`. **Inputs nunca ficam abaixo de 16px**, para o iOS não dar zoom.

| Elemento | Tamanho | Fonte / peso |
| --- | --- | --- |
| Título de página (`.pagina-topo h1`) | 34px (`line-height: 1`) | Condensada 700 |
| Título do perfil (`.perfil-cabeca h2`) e da sessão (`.topo-sessao h1`) | 26px | Condensada 700 |
| Contagem do perfil (`.contagem b`) | 28px | Condensada 700 |
| Valor de estatística (`.stat b`) | 30px | Condensada 700 |
| Frente do cartão no estudo | 22px | Barlow 400 |
| Verso do cartão no estudo | 18px | Barlow 400 |
| Código em bloco (`.texto-cartao pre`) | 14px, `line-height: 1.5` | Mono |
| Botão primário | 20px (22px no `.grande`) | Condensada 700 |
| Texto padrão | 16px | Barlow 400 |
| Sobretítulo (`.sobretitulo`) | 13px, MAIÚSCULAS, `letter-spacing: .08em` | Barlow 700, `--suave` |
| Legenda, intervalo do botão de resposta, meta da lista | 13–15px | Barlow ou condensada, `--suave` |

## Espaçamento, raios e tamanhos

- **Espaçamento:** escala `4 · 8 · 12 · 16 · 20 · 24`. Margem lateral de **16px** no celular e **40px** no desktop.
- **Raios:** `--raio-p` 12px (inputs, itens da barra lateral), 14px (botões), `--raio` 16px (estatísticas, botão largo), 20px (`.cartao`), metade da altura (chips, selo, avatar, círculo de marcar).
- **Alvos de toque:** 44px (ícones, setas, avatar, círculo de marcar), 48px (inputs e botões), 56px (botão primário grande, botão largo, linhas de dia). Não crie alvos menores que 44px.

## Layout

| | Celular (< 960px) | Desktop (≥ 960px) |
| --- | --- | --- |
| Navegação | `.tabbar` fixa embaixo, 72px + safe area, 3 abas (*Estudar*, *Cartões*, *Progresso*) | Barra lateral de 248px com marca e as 3 abas |
| Conteúdo | Coluna de até 640px, centralizada | Até 1120px, alinhado à esquerda |
| Estudar | Título e avatar no topo; um `.perfil-card` por perfil ativo; "Novo perfil"; arquivados recolhidos | Grade de cards (mínimo 340px) |
| Sessão | Topo (voltar, perfil, restantes, ⋯); cartão; ações grudadas acima da barra (`.acoes-estudo`, `position: sticky`) | Coluna de até 720px; ações grudadas a 16px do fim |
| Cartões | Título, Importar + Adicionar, busca e 3 filtros em grade | Título e ações na mesma linha; busca e filtros na linha de baixo; lista até 760px |
| Progresso | 4 estatísticas em 2×2 e a lista por perfil | 4 estatísticas numa linha |

- Tudo que fica fixo embaixo se posiciona acima de `--altura-nav` + `--seguro-baixo`.
- **Não crie outros breakpoints** sem necessidade clara.

## Componentes

Reutilize estes componentes antes de criar um novo. Os que vêm do `gym`/`account`/`MyEnglish` têm o mesmo CSS de lá.

| Classe | O que é | Observações |
| --- | --- | --- |
| `.botao` / `.botao.primario` / `.grande` | Botões base e ação principal | Só um primário por tela |
| `.botao.largo` | Botão comum de largura total, 56px | "Novo perfil" |
| `.botao.perigo` | Ação destrutiva (borda e texto `--erro`) | "Apagar". Pede confirmação no segundo toque (o texto muda para "Toque de novo…" / "Apagar N cartões?" por 4 s). Nada de `confirm()` |
| `.icone` | Botão só com ícone, redondo | **Sempre com `aria-label`** |
| `.cartao`, `.sobretitulo`, `.pagina-topo`, `.dica`, `.vazio` | Base de superfície e texto | `.vazio` aceita um botão de ação embaixo do texto |
| `.conta` / `.avatar` / `.menu-conta` | Menu da conta: e-mail e "Sair" | Só no topo da aba Estudar. `.menu-conta` também é usado no menu ⋯ da sessão (dentro de `.menu-ancora`) |
| `.dialogo` | `<dialog>` nativo com `.cartao`, aberto com `showModal()` | Perfil, cartão e importação. Erros em `.erro-dialogo` (`role="alert"`), avisos que não impedem em `.aviso-dialogo` (`--desce`). `.dialogo-acoes .esquerda` guarda as ações secundárias (arquivar, suspender, apagar) à esquerda; Cancelar e a ação primária à direita |
| `.campos-2` | Grade de 2 colunas de campos | Opções do perfil |
| `.perfil-card` | Card do perfil na aba Estudar: nome + ⚙, `.contagens` (novos, aprendendo, a revisar), seletor de tag e a ação | Ação = "Estudar" (primário grande) se há o que estudar, senão `.em-dia` (verde, com check) |
| `.contagens` / `.contagem` | 3 números com legenda | `.zero` deixa o número em `--apagado` |
| `.em-dia` | Faixa verde de 56px com check | "Em dia" ou "Nada para hoje nesta tag" |
| `.topo-sessao` | Cabeçalho da sessão: voltar, tag em sobretítulo, perfil, restantes (`novos · aprendendo · a revisar`), menu ⋯ | |
| `.cartao-estudo` | Cartão da sessão: sobretítulo "Novo", frente centralizada; com `.revelado`, a frente sobe e o verso aparece abaixo de uma linha | `aria-live="polite"` |
| `.texto-cartao` | Texto de cartão renderizado por `markdown()` | `code` em linha e `pre` com `--fonte-mono` sobre `--superficie-2`; `pre` rola na horizontal |
| `.acoes-estudo` / `.respostas` / `.resposta` | Ações da sessão: "Mostrar resposta" ou os 4 botões com o intervalo embaixo | "Bom" é o primário; "Errei" usa `--desce`. Alvos de 64px |
| `.fim-sessao` | "Pronto por hoje" (selo verde de 72px) ou "Volte daqui a pouco" | |
| `.lista-cartoes` / `.linha-cartao` | Lista de cartões: frente em texto puro numa linha e meta (estado · perfil · tags) | Estado "suspenso" em `--desce` |
| `.filtros` | 3 selects em grade (perfil, tag, estado) | |
| `.previa-importacao` / `.erros-importacao` | Números da prévia (novos · duplicados · com erro) e a lista de erros por linha | |
| `.barras-cat` | Lista por perfil na aba Progresso | |
| `.resumo` / `.stat` | Estatísticas (rótulo + valor grande) | 2 colunas no celular, 4 no desktop |
| `.busca` | Input com ícone de lupa | `type="search"` + `aria-label` |
| `#aviso` | Toast (verde para sucesso, `.erro` para vermelho) | Chamado via `aviso()`; some em 3,5s |

## Ícones

- SVG inline, `viewBox="0 0 24 24"`, `fill="none"`, `stroke="currentColor"`, `stroke-linecap/linejoin="round"`, `stroke-width` entre 2 e 3, sempre com `aria-hidden="true"`.
- A marca são dois cartões empilhados, no mesmo quadrado laranja do gym, do account e do MyEnglish.
- No JS, use o objeto `ICONE` e o helper `svg()`. Não use biblioteca de ícones nem emoji como ícone.

## Movimento e acessibilidade

- O aviso aparece em `.25s`. Sem animação decorativa. `prefers-reduced-motion` desliga tudo.
- Foco visível: `:focus-visible` com contorno laranja de 2px. Não remova outlines.
- Estado sempre via ARIA: `aria-current="page"` (aba), `aria-expanded` (menus), `aria-live` no cartão de estudo e na prévia de importação.
- Cor nunca é o único sinal: perfil em dia também tem o check e o texto "Em dia"; cartão suspenso também diz "suspenso".

## Texto da interface

- Português do Brasil, tom direto e informal. Termos em inglês só no conteúdo de estudo.
- Botões começam com verbo e são curtos: "Estudar", "Mostrar resposta", "Adicionar cartão", "Importar". As respostas são as exceções: "Errei", "Difícil", "Bom", "Fácil".
- Títulos e botões usam só a primeira letra maiúscula.
- Avisos de sucesso são curtos ("Cartão criado!", "12 cartões importados!"). Erros começam com "Não foi possível …".

## Checklist para mudanças visuais

- [ ] Usei tokens e componentes existentes (ou criei token novo em `:root`)
- [ ] Testei em ~375px e em ≥ 960px
- [ ] Alvos de toque com 44px ou mais, inputs com 16px ou mais
- [ ] Elementos fixos respeitam a barra inferior e a safe area
- [ ] Estados (atual, feito, desabilitado, vazio, erro) estão cobertos
- [ ] ARIA e `aria-label` corretos, foco visível
- [ ] Atualizei este arquivo se criei um padrão novo
