UPPGIFTSKOLL – LOKAL VERSION 3

Uppgifterna sparas lokalt i webbläsaren på den här enheten. Orange design med moderna kort och en liten konfettianimation när en uppgift markeras klar.

FUNKTIONER
- Skapa, ändra och ta bort uppgifter
- Startdatum, deadline och prioritet
- Engångsuppgifter och återkommande uppgifter
- Tilldela en uppgift till en eller flera personer
- Flytta uppgifter mellan Uppgifter, Pågående och Klar
- Klara uppgifter flyttas till Historik efter fem dagar
- Klarmarkering med namn och kommentar
- Exportera och importera säkerhetskopia som JSON
- Påminnelser och webbläsarnotiser
- Separata startsidor för SW och JS; välj användare med "Ändra användare"
- Varje kolumn visar upp till fem uppgifter med närmast deadline, i kompakta kort utan beskrivningar

SW ser uppgifter tilldelade SW, FA eller S. JS ser uppgifter tilldelade JS, FA eller S.
Vald användare sparas lokalt i webbläsaren, så varje enhet kan ha sin egen vy.

MOLNSYNK MED SUPABASE

1. Skapa ett kostnadsfritt projekt på supabase.com.
2. Öppna SQL Editor i projektet och kör följande SQL:

create table if not exists public.uppgiftskoll_state (
  id text primary key,
  payload jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.uppgiftskoll_state enable row level security;

create policy "Shared app read" on public.uppgiftskoll_state
  for select using (true);

create policy "Shared app insert" on public.uppgiftskoll_state
  for insert with check (true);

create policy "Shared app update" on public.uppgiftskoll_state
  for update using (true) with check (true);

3. I Supabase, öppna Settings > API. Kopiera Project URL och anon/public key.
4. Öppna Uppgiftskoll på varje enhet, gå till Molnsynk och ange samma uppgifter.
5. Klicka Anslut och synka. Alla ändringar synkas automatiskt var 15:e sekund och vid sparning.
