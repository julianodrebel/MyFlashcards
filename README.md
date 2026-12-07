# Flashcards

Personal spaced-repetition flashcards web app, in the spirit of Anki: profiles (e.g. English, Programming), cards in simple Markdown with tags, daily study scheduled by FSRS, and import from Anki text files. Works on phone and desktop, synced through Supabase.

Single `index.html` (HTML, CSS and an ES module), no build step. Backend is Supabase (Auth + Postgres with RLS), shared with the `gym`, `account` and `MyEnglish` apps; this app's tables live in the `flashcards` schema. Scheduling runs in the browser with [`ts-fsrs`](https://github.com/open-spaced-repetition/ts-fsrs) (FSRS-6). Hosted on Cloudflare Workers static assets at `flashcards.julianodrebel.com.br`.

## Features

- **Profiles**: one per subject, each with its own options: new cards per day (20), reviews per day (200), desired retention (90%), learning steps (`1m 10m`), relearning steps (`10m`), maximum interval and an optional language (`en-US`) used as the `lang` of the card text. Profiles can be archived or deleted (with everything in them).
- **Study**: the Study tab shows, per profile, today's new, learning and review counts within the daily limits. Study the whole profile or only one tag. Show the answer, then grade with Again / Hard / Good / Easy, each showing its next interval. Undo the last answer, edit or suspend the current card, keyboard shortcuts on desktop (space or Enter shows the answer, 1–4 grade, Ctrl+Z or z undoes). The study day starts at 4 a.m. local time.
- **Cards**: front and back in simple Markdown (`**bold**`, `*italic*`, `` `code` `` and fenced code blocks, no syntax highlighting), tags, duplicate warning (same front in the same profile). Card list with accent-insensitive search and filters by profile, tag and state (new, learning, review, suspended, many lapses).
- **Import**: Anki text files (`.txt`/`.csv`): `#separator`, `#html`, `#tags` and `#tags column` headers, quoted fields with line breaks. Preview shows new, duplicate (skipped) and invalid lines before importing.
- **Progress**: cards studied today, share without "Again", streak of study days and cards per state per profile.
- **Sync**: everything is stored in Supabase; counts are refetched when the tab becomes visible again.
- Sign in with e-mail/password or Google. There is no sign-up screen; accounts are created in the Supabase dashboard.

## Running locally

```bash
npx serve .        # or: python -m http.server 8000
```

Opening the file via `file://` does not work (ES modules). Self-tests of the pure functions run in the console when the URL has `?testes` (e.g. `http://localhost:3000/?testes`).

## Supabase setup

1. Run the script below in the SQL Editor (it is idempotent).
2. **Project Settings → API → Exposed schemas**: add `flashcards` next to the existing ones (`public`, `financas`, `english`).
3. **Authentication → URL Configuration → Redirect URLs**: add `https://flashcards.julianodrebel.com.br` (and the local URL if you want Google sign-in locally). Do not change the Site URL.

```sql
-- =====================================================================
-- Flashcards · backend Supabase em schema próprio: flashcards
-- Rode este arquivo inteiro no SQL Editor do projeto (o mesmo do gym,
-- account e MyEnglish). Pode ser executado mais de uma vez (idempotente).
--
-- Depois de rodar: Project Settings > API (Data API) > Exposed schemas
-- e adicione "flashcards" junto com public, financas e english.
--
-- Modelo:
--   flashcards.profiles    1 linha por perfil (Inglês, Programação…) com as opções de estudo
--   flashcards.notes       conteúdo (frente, verso, tags)
--   flashcards.cards       o que é estudado; estado do FSRS em jsonb + cópias para a fila
--   flashcards.reviews     1 linha por resposta (histórico, desfazer, estatísticas)
--   flashcards.user_state  1 linha por usuário (hora de virada do dia, último perfil)
--
-- O app só escreve em cards a coluna "suspended" e não escreve em reviews:
-- criar cartões, responder e desfazer passam pelas funções create_notes,
-- answer_card e undo_review, que mudam cartão e histórico juntos.
-- =====================================================================

-- ---------- 0. Schema ----------
create schema if not exists flashcards;
comment on schema flashcards is 'Flashcards (app pessoal de repetição espaçada).';

-- ---------- 1. Perfis ----------
create table if not exists flashcards.profiles (
  id                uuid         primary key default gen_random_uuid(),
  user_id           uuid         not null default auth.uid() references auth.users (id) on delete cascade,
  name              text         not null check (char_length(btrim(name)) between 1 and 60),
  language          text         check (language is null or language ~ '^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,8})*$'),
  new_per_day       smallint     not null default 20  check (new_per_day between 0 and 9999),
  reviews_per_day   smallint     not null default 200 check (reviews_per_day between 0 and 9999),
  desired_retention numeric(3,2) not null default 0.90 check (desired_retention between 0.70 and 0.99),
  learning_steps    text[]       not null default '{1m,10m}'
                    check (array_to_string(learning_steps, ' ') ~ '^([0-9]+[mhd]( [0-9]+[mhd])*)?$'),
  relearning_steps  text[]       not null default '{10m}'
                    check (array_to_string(relearning_steps, ' ') ~ '^([0-9]+[mhd]( [0-9]+[mhd])*)?$'),
  maximum_interval  integer      not null default 36500 check (maximum_interval between 1 and 36500),
  position          integer      not null default 0,
  archived_at       timestamptz,
  created_at        timestamptz  not null default now(),
  unique (user_id, name)
);
comment on table flashcards.profiles is 'Perfis de estudo, cada um com as próprias opções.';

-- ---------- 2. Notas ----------
create table if not exists flashcards.notes (
  id          uuid        primary key default gen_random_uuid(),
  user_id     uuid        not null default auth.uid() references auth.users (id) on delete cascade,
  profile_id  uuid        not null references flashcards.profiles (id) on delete cascade,
  front       text        not null check (char_length(front) between 1 and 10000),
  back        text        not null check (char_length(back) between 1 and 10000),
  front_key   text        not null default '',   -- frente normalizada (duplicados), preenchida pelo app
  tags        text[]      not null default '{}',
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now()
);
comment on table flashcards.notes is 'Conteúdo dos cartões (Markdown simples).';
create index if not exists notes_profile_front_key on flashcards.notes (profile_id, front_key);
create index if not exists notes_tags on flashcards.notes using gin (tags);

-- ---------- 3. Cartões ----------
create table if not exists flashcards.cards (
  id           uuid        primary key default gen_random_uuid(),
  user_id      uuid        not null default auth.uid() references auth.users (id) on delete cascade,
  note_id      uuid        not null references flashcards.notes (id) on delete cascade,
  profile_id   uuid        not null references flashcards.profiles (id) on delete cascade,
  kind         text        not null default 'forward' check (kind in ('forward')),
  fsrs         jsonb       not null,               -- estado completo do cartão como a ts-fsrs devolve
  state        smallint    not null default 0 check (state between 0 and 3),   -- 0 novo, 1 aprendendo, 2 revisão, 3 reaprendendo
  due          timestamptz not null default now(),
  reps         integer     not null default 0,
  lapses       integer     not null default 0,
  last_review  timestamptz,
  suspended    boolean     not null default false,
  new_order    bigint      not null default 0,
  created_at   timestamptz not null default now(),
  unique (note_id, kind)
);
comment on table flashcards.cards is 'Cartões estudados. fsrs é a fonte da verdade; state/due/reps/lapses/last_review são cópias para a fila.';
create index if not exists cards_fila on flashcards.cards (profile_id, state, due);
create index if not exists cards_novos on flashcards.cards (profile_id, new_order) where state = 0;

-- ---------- 4. Respostas ----------
create table if not exists flashcards.reviews (
  id           uuid        primary key default gen_random_uuid(),
  user_id      uuid        not null default auth.uid() references auth.users (id) on delete cascade,
  card_id      uuid        not null references flashcards.cards (id) on delete cascade,
  profile_id   uuid        not null references flashcards.profiles (id) on delete cascade,
  rating       smallint    not null check (rating between 1 and 4),   -- 1 Errei, 2 Difícil, 3 Bom, 4 Fácil
  state_before smallint    not null check (state_before between 0 and 3),
  card_before  jsonb       not null,                -- cartão antes da resposta (base do desfazer)
  revlog       jsonb,                               -- registro de revisão da ts-fsrs
  reviewed_at  timestamptz not null default now(),
  duration_ms  integer     check (duration_ms between 0 and 600000)
);
comment on table flashcards.reviews is 'Uma linha por resposta. Só as funções answer_card e undo_review escrevem aqui.';
create index if not exists reviews_perfil_dia on flashcards.reviews (profile_id, reviewed_at);
create index if not exists reviews_cartao on flashcards.reviews (card_id, reviewed_at desc);
create index if not exists reviews_usuario_dia on flashcards.reviews (user_id, reviewed_at desc);

-- ---------- 5. Estado do usuário ----------
create table if not exists flashcards.user_state (
  user_id         uuid        primary key default auth.uid() references auth.users (id) on delete cascade,
  day_starts_at   smallint    not null default 4 check (day_starts_at between 0 and 23),
  last_profile_id uuid        references flashcards.profiles (id) on delete set null,
  updated_at      timestamptz not null default now()
);
comment on table flashcards.user_state is 'Hora em que o dia de estudo vira e último perfil estudado.';

-- ---------- 6. Triggers ----------
create or replace function flashcards.touch_updated_at()
returns trigger
language plpgsql
set search_path = ''
as $$
begin
  new.updated_at := now();
  return new;
end;
$$;

drop trigger if exists notes_touch on flashcards.notes;
create trigger notes_touch before update on flashcards.notes
  for each row execute function flashcards.touch_updated_at();
drop trigger if exists user_state_touch on flashcards.user_state;
create trigger user_state_touch before update on flashcards.user_state
  for each row execute function flashcards.touch_updated_at();

-- Mantém cards.profile_id igual ao perfil da nota (o app não pode alterar cards direto)
create or replace function flashcards.sync_card_profile()
returns trigger
language plpgsql
security definer
set search_path = ''
as $$
begin
  if new.profile_id is distinct from old.profile_id then
    update flashcards.cards set profile_id = new.profile_id
     where note_id = new.id and user_id = new.user_id;
  end if;
  return new;
end;
$$;

drop trigger if exists notes_sync_profile on flashcards.notes;
create trigger notes_sync_profile after update of profile_id on flashcards.notes
  for each row execute function flashcards.sync_card_profile();

-- ---------- 7. Funções chamadas pelo app ----------
-- security definer: o app não escreve direto em cards (fora suspended) nem em reviews.
-- Cada função confere que tudo o que lê e grava é do usuário logado.

create or replace function flashcards.create_notes(p_profile_id uuid, p_notes jsonb)
returns integer
language plpgsql
security definer
set search_path = ''
as $$
declare
  v_user uuid := auth.uid();
  v_item jsonb;
  v_note uuid;
  v_n    integer := 0;
begin
  if v_user is null then raise exception 'not authenticated'; end if;
  if not exists (select 1 from flashcards.profiles where id = p_profile_id and user_id = v_user) then
    raise exception 'profile not found';
  end if;
  if jsonb_typeof(p_notes) is distinct from 'array' then raise exception 'p_notes must be an array'; end if;

  for v_item in select value from jsonb_array_elements(p_notes) loop
    insert into flashcards.notes (user_id, profile_id, front, back, front_key, tags)
    values (v_user, p_profile_id, v_item->>'front', v_item->>'back', coalesce(v_item->>'front_key', ''),
            coalesce(array(select jsonb_array_elements_text(coalesce(v_item->'tags', '[]'::jsonb))), '{}'))
    returning id into v_note;

    insert into flashcards.cards (user_id, note_id, profile_id, kind, fsrs, state, due, new_order)
    values (v_user, v_note, p_profile_id, 'forward', v_item->'fsrs', 0,
            coalesce((v_item->>'due')::timestamptz, now()), coalesce((v_item->>'new_order')::bigint, 0));
    v_n := v_n + 1;
  end loop;
  return v_n;
end;
$$;

create or replace function flashcards.answer_card(
  p_card_id uuid, p_fsrs jsonb, p_state smallint, p_due timestamptz, p_reps integer, p_lapses integer,
  p_last_review timestamptz, p_rating smallint, p_revlog jsonb, p_duration_ms integer)
returns uuid
language plpgsql
security definer
set search_path = ''
as $$
declare
  v_user   uuid := auth.uid();
  v_card   flashcards.cards;
  v_review uuid;
begin
  if v_user is null then raise exception 'not authenticated'; end if;
  select * into v_card from flashcards.cards where id = p_card_id and user_id = v_user for update;
  if not found then raise exception 'card not found'; end if;

  insert into flashcards.reviews (user_id, card_id, profile_id, rating, state_before, card_before, revlog, duration_ms)
  values (v_user, v_card.id, v_card.profile_id, p_rating, v_card.state,
          jsonb_build_object('fsrs', v_card.fsrs, 'state', v_card.state, 'due', v_card.due, 'reps', v_card.reps,
                             'lapses', v_card.lapses, 'last_review', v_card.last_review),
          p_revlog, least(greatest(coalesce(p_duration_ms, 0), 0), 600000))
  returning id into v_review;

  update flashcards.cards
     set fsrs = p_fsrs, state = p_state, due = p_due, reps = p_reps, lapses = p_lapses, last_review = p_last_review
   where id = v_card.id;
  return v_review;
end;
$$;

create or replace function flashcards.undo_review(p_review_id uuid)
returns void
language plpgsql
security definer
set search_path = ''
as $$
declare
  v_user uuid := auth.uid();
  v_r    flashcards.reviews;
begin
  if v_user is null then raise exception 'not authenticated'; end if;
  select * into v_r from flashcards.reviews where id = p_review_id and user_id = v_user;
  if not found then raise exception 'review not found'; end if;
  perform 1 from flashcards.cards where id = v_r.card_id and user_id = v_user for update;
  if exists (select 1 from flashcards.reviews where card_id = v_r.card_id and reviewed_at > v_r.reviewed_at) then
    raise exception 'only the latest review of a card can be undone';
  end if;

  update flashcards.cards
     set fsrs        = v_r.card_before->'fsrs',
         state       = (v_r.card_before->>'state')::smallint,
         due         = (v_r.card_before->>'due')::timestamptz,
         reps        = (v_r.card_before->>'reps')::integer,
         lapses      = (v_r.card_before->>'lapses')::integer,
         last_review = (v_r.card_before->>'last_review')::timestamptz
   where id = v_r.card_id;
  delete from flashcards.reviews where id = v_r.id;
end;
$$;

-- ---------- 8. Permissões ----------
-- Usuário logado usa o schema; visitante anônimo não tem acesso nenhum.
revoke all on schema flashcards from anon;
revoke all on all tables in schema flashcards from anon;
revoke all on all tables in schema flashcards from authenticated;
grant usage on schema flashcards to authenticated, service_role;

grant select, insert, update, delete on flashcards.profiles   to authenticated;
grant select, insert, update, delete on flashcards.notes      to authenticated;
grant select                         on flashcards.cards      to authenticated;
grant update (suspended)             on flashcards.cards      to authenticated;
grant select                         on flashcards.reviews    to authenticated;
grant select, insert, update         on flashcards.user_state to authenticated;
grant all on all tables in schema flashcards to service_role;

revoke execute on all functions in schema flashcards from public, anon, authenticated;
grant execute on function flashcards.create_notes(uuid, jsonb) to authenticated;
grant execute on function flashcards.answer_card(uuid, jsonb, smallint, timestamptz, integer, integer, timestamptz, smallint, jsonb, integer) to authenticated;
grant execute on function flashcards.undo_review(uuid) to authenticated;
grant execute on all functions in schema flashcards to service_role;

-- ---------- 9. RLS: cada usuário só enxerga as próprias linhas ----------
alter table flashcards.profiles   enable row level security;
alter table flashcards.notes      enable row level security;
alter table flashcards.cards      enable row level security;
alter table flashcards.reviews    enable row level security;
alter table flashcards.user_state enable row level security;

drop policy if exists "profiles_select_own" on flashcards.profiles;
drop policy if exists "profiles_insert_own" on flashcards.profiles;
drop policy if exists "profiles_update_own" on flashcards.profiles;
drop policy if exists "profiles_delete_own" on flashcards.profiles;
create policy "profiles_select_own" on flashcards.profiles
  for select to authenticated using ((select auth.uid()) = user_id);
create policy "profiles_insert_own" on flashcards.profiles
  for insert to authenticated with check ((select auth.uid()) = user_id);
create policy "profiles_update_own" on flashcards.profiles
  for update to authenticated using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id);
create policy "profiles_delete_own" on flashcards.profiles
  for delete to authenticated using ((select auth.uid()) = user_id);

-- Nota só pode apontar para um perfil do próprio usuário
drop policy if exists "notes_select_own" on flashcards.notes;
drop policy if exists "notes_insert_own" on flashcards.notes;
drop policy if exists "notes_update_own" on flashcards.notes;
drop policy if exists "notes_delete_own" on flashcards.notes;
create policy "notes_select_own" on flashcards.notes
  for select to authenticated using ((select auth.uid()) = user_id);
create policy "notes_insert_own" on flashcards.notes
  for insert to authenticated with check ((select auth.uid()) = user_id and exists (
    select 1 from flashcards.profiles p where p.id = profile_id and p.user_id = (select auth.uid())));
create policy "notes_update_own" on flashcards.notes
  for update to authenticated using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id and exists (
    select 1 from flashcards.profiles p where p.id = profile_id and p.user_id = (select auth.uid())));
create policy "notes_delete_own" on flashcards.notes
  for delete to authenticated using ((select auth.uid()) = user_id);

drop policy if exists "cards_select_own" on flashcards.cards;
drop policy if exists "cards_update_own" on flashcards.cards;
create policy "cards_select_own" on flashcards.cards
  for select to authenticated using ((select auth.uid()) = user_id);
create policy "cards_update_own" on flashcards.cards
  for update to authenticated using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id);

drop policy if exists "reviews_select_own" on flashcards.reviews;
create policy "reviews_select_own" on flashcards.reviews
  for select to authenticated using ((select auth.uid()) = user_id);

drop policy if exists "user_state_select_own" on flashcards.user_state;
drop policy if exists "user_state_insert_own" on flashcards.user_state;
drop policy if exists "user_state_update_own" on flashcards.user_state;
create policy "user_state_select_own" on flashcards.user_state
  for select to authenticated using ((select auth.uid()) = user_id);
create policy "user_state_insert_own" on flashcards.user_state
  for insert to authenticated with check ((select auth.uid()) = user_id);
create policy "user_state_update_own" on flashcards.user_state
  for update to authenticated using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id);

-- =====================================================================
-- 10. Conferência (deve listar 5 tabelas com rls = true, 14 políticas
--     e, em cards, só "suspended" com UPDATE para authenticated)
-- =====================================================================
select c.relname as tabela, c.relrowsecurity as rls
from pg_class c join pg_namespace n on n.oid = c.relnamespace
where n.nspname = 'flashcards' and c.relkind = 'r'
order by 1;

select tablename, policyname, cmd
from pg_policies
where schemaname = 'flashcards'
order by tablename, cmd;

select table_name, privilege_type, coalesce(column_name, '(tabela)') as coluna
from (
  select table_name, privilege_type, null::text as column_name from information_schema.role_table_grants
   where table_schema = 'flashcards' and grantee = 'authenticated'
  union all
  select table_name, privilege_type, column_name from information_schema.column_privileges
   where table_schema = 'flashcards' and grantee = 'authenticated' and table_name = 'cards' and privilege_type = 'UPDATE'
) g
order by 1, 2, 3;
```

## Upgrading an existing database

No migrations yet.

## Deploy

Pushing to GitHub triggers the Cloudflare pipeline (`main` is production, other branches get previews). `wrangler.jsonc` maps the custom domain; `.assetsignore` keeps everything but `index.html` out of the site.
