# Dodisa Containers — site

Site institucional da Dodisa Containers: apresenta os containers e projetos da empresa, permite simular e configurar um container e pedir orçamento. Tem um painel administrativo (CMS) embutido para editar o conteúdo publicado sem mexer no código.

## Stack

- React 19 + TypeScript, Vite 6
- Tailwind CSS 4 (`@tailwindcss/vite`), Motion, lucide-react
- Three.js (visualização 3D do container) e Leaflet (mapa de atendimento)
- Supabase: banco (conteúdo do CMS), Storage (imagens e vídeos) e Auth (login do painel)
- Hospedagem: Vercel (site estático + função em `api/` + Vercel Cron)

## Estrutura

```
api/keepalive.ts         Função Vercel chamada 1x/dia pelo Cron: leitura simples no Supabase
                         para o projeto do plano Free não ser pausado por inatividade
src/App.tsx              Montagem da página; rotas /orcamento e /admin/preview
src/context/AppContext.tsx  Estado do site: carrega o conteúdo publicado, rascunhos e login do painel
src/components/          Seções do site (Hero, grade de containers, projetos, FAQ, mapa...) e o painel (AdminPanel)
src/components/configurator/  Configurador passo a passo do container (tamanho, piso, portas, elétrica...)
src/data.ts              Conteúdo padrão do site (usado quando não há conteúdo publicado no Supabase)
src/data/materials/      Catálogo de materiais e opções do configurador
src/lib/supabase.ts      Cliente Supabase (carregado sob demanda) e mensagens de erro de escrita
supabase/schema.sql      Tabelas, políticas e bucket de Storage usados pelo site
supabase/security_hardening_2026_09.sql  Restringe escritas a admins autenticados (tabela cms_admins)
vercel.json              Cron, rewrite de SPA e cabeçalhos de cache/segurança
```

## Conteúdo e painel (CMS)

- O texto, imagens e links de cada seção ficam no Supabase, nas tabelas `published_content` (o que o site mostra) e `draft_content` (rascunhos do painel), mais `site_settings` (logo e favicon). Arquivos enviados vão para o bucket `site-assets`.
- Sem conteúdo publicado, o site usa os valores padrão de `src/data.ts`.
- O painel exige login (Supabase Auth, e-mail e senha). Escritas só são aceitas para usuários cadastrados na tabela `cms_admins`.

### Banco (Supabase)

Os scripts em `supabase/` não rodam sozinhos. Para um projeto novo, execute no SQL Editor do Supabase, nesta ordem:

1. `supabase/schema.sql`
2. `supabase/security_hardening_2026_09.sql`

Depois, crie o usuário do painel em Authentication, inclua-o em `cms_admins` e desative o cadastro público de usuários.

## Variáveis de ambiente

Veja [.env.example](.env.example). O código lê apenas:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

São usadas no front-end (embutidas no build) e pela função `api/keepalive.ts`. Configure as duas nas variáveis de ambiente do projeto na Vercel e, para rodar localmente, num arquivo `.env.local` (ignorado pelo git). Sem elas o site abre com o conteúdo padrão, mas sem CMS.

Use somente a chave **anon** (pública). Nunca coloque a `service_role` key no front-end nem neste repositório, que é público.

## Como rodar

Pré-requisito: Node.js 20+.

```bash
npm install
cp .env.example .env.local   # e preencha os valores
npm run dev       # http://localhost:3000
npm run lint      # checagem de tipos (tsc --noEmit)
npm run build     # gera dist/
npm run preview   # serve o build localmente
```

A função `api/keepalive.ts` só roda na Vercel (ou com `vercel dev`).

## Deploy

Projeto `dodisa-containers` na Vercel (time SANTARELLA). Todo push na branch `main` gera deploy de produção automaticamente; outras branches geram deploys de preview. O Cron do keep-alive é configurado em `vercel.json`.
