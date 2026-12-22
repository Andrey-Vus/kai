# kai

-- pgvector im Free Tier aktivieren
create extension if not exists vector;

-- 1. Chat-Nachrichten
create table if not exists public.kai_messages (
  id uuid primary key default gen_random_uuid(),
  role text not null check (role in ('user', 'assistant', 'system')),
  content text not null,
  created_at timestamptz not null default now()
);

-- 2. System-Prompts
create table if not exists public.kai_prompts (
  slot int primary key check (slot between 0 and 2),
  content text not null,
  updated_at timestamptz not null default now()
);

-- 3. Gezielter Wissensspeicher ("Merken") mit optionalem Embedding
create table if not exists public.kai_memories (
  id uuid primary key default gen_random_uuid(),
  title text,
  content text not null,
  tags text[] default '{}',
  embedding vector(1536), -- optional für pgvector-Suche
  created_at timestamptz not null default now()
);

-- Volltext-/Index für schnelle Suche
create index if not exists idx_kai_memories_created_at on public.kai_memories(created_at desc);

-- RLS aktivieren (für Single-User-Demo / Prototyp mit Anon-Key)
-- Für produktiven Einsatz auf GitHub Pages besser mit Supabase Auth (auth.uid() = user_id) absichern!
alter table public.kai_messages enable row level security;
alter table public.kai_prompts enable row level security;
alter table public.kai_memories enable row level security;

create policy "allow_all_messages" on public.kai_messages for all using (true) with check (true);
create policy "allow_all_prompts"  on public.kai_prompts  for all using (true) with check (true);
create policy "allow_all_memories" on public.kai_memories for all using (true) with check (true);
