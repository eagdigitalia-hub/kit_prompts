# Prompt padrão: ligar o formulário de um site ao Supabase

Modelo reutilizável, tirado do processo usado no site da Dra. Marina (site estático + Edge Function + tabela com RLS + deploy no Cloudflare).

**Como usar:** copie o bloco abaixo, preencha os campos entre `{{ }}` e cole numa sessão do Claude Code aberta na pasta do site. Se não souber algum valor, apague a linha: o Claude vai perguntar ou usar o padrão indicado.

---

```text
Quero ligar o formulário de contato deste site a um banco no Supabase, com segurança de produção.
Siga a arquitetura e as etapas abaixo, nesta ordem. Antes de alterar qualquer coisa, leia o projeto
e me mostre um plano curto. Peça minha confirmação antes de criar projeto, aplicar migration ou fazer deploy.

## Dados do projeto
- Nome do cliente/negócio: {{NOME_DO_CLIENTE}}
- Pasta do site: {{./site}}  (HTML/CSS/JS estático, ou informe o framework: {{Astro/Next/Vite}})
- Projeto Supabase: {{ID_DO_PROJETO ou "crie um novo na organização X, região sa-east-1"}}
- Hospedagem: {{Cloudflare Workers/Pages}} — nome do projeto: {{nome-do-site}}
- Domínio próprio (se já houver): {{https://www.dominio.com.br}}
- Campos do formulário: {{nome, e-mail, telefone com país, consentimento LGPD}}
- Campos extras (opcional): {{mensagem, serviço de interesse, melhor horário...}}
- Texto do consentimento: {{"Autorizo a equipe de NOME a entrar em contato comigo pelos dados informados, conforme a LGPD."}}
- Mensagem de sucesso: {{"Recebemos seus dados! Entraremos em contato em breve."}}
- Onde o formulário abre: {{modal acionado pelos botões "Agendar"/"Entre em contato" | seção fixa na página}}

## Arquitetura obrigatória
Navegador → fetch POST JSON → Edge Function pública do Supabase → insert com service role → tabela com RLS.
- O site NUNCA fala direto com a tabela: nada de anon key, supabase-js ou REST no front-end.
- Nenhuma chave secreta no repositório. A service role só existe dentro da Edge Function (variável de ambiente do Supabase).

## Etapa 1 — Banco (migration em supabase/migrations/<timestamp>_leads_contato.sql)
1. Tabela `public.leads`: id uuid, created_at, os campos do formulário com CHECKs
   (tamanho do nome 2–120, e-mail minúsculo e ≤254, telefone em E.164 `^\+[1-9][0-9]{7,14}$`, país ISO-2),
   `consentimento_em timestamptz not null`, colunas de rastreio (utm_source, utm_medium, utm_campaign,
   utm_term, utm_content, gclid, fbclid, referrer, landing_page) e user_agent, todas com limite de 500 caracteres.
   Índice em created_at desc.
2. Tabela `public.lead_rate_limits (chave, janela, contagem)` para rate limit em janela fixa.
3. RLS ligado E forçado nas duas tabelas, SEM policies, e `revoke all ... from anon, authenticated`.
4. Função `public.consumir_rate_limit(p_chave, p_max, p_janela_seg) returns boolean`:
   security definer, `set search_path = ''`, upsert atômico; execute só para service_role.
5. pg_cron apagando contadores com mais de 2 dias, uma vez por dia.
6. Aplique a migration e rode os advisors de segurança do Supabase; corrija o que aparecer.

## Etapa 2 — Edge Function `enviar-contato` (supabase/functions/enviar-contato/index.ts)
- `verify_jwt = false` em supabase/config.toml (endpoint público; a proteção fica dentro da função).
- Bloco de CONFIGURAÇÃO no topo com:
  - ORIGENS_PERMITIDAS: URL de produção do Workers (`https://<nome>.<conta>.workers.dev`),
    do Pages (`https://<nome>.pages.dev`) e o domínio próprio (com e sem www), se houver.
  - ORIGENS_REGEX: prévias do Pages (`https://<hash>.<nome>.pages.dev`) e localhost/127.0.0.1 com porta.
  - LIMITES: 5 envios por IP a cada 10 min, 3 por e-mail por dia, teto global de 200 por hora.
  - Corpo máximo de 4 KB; tempo mínimo de preenchimento de 2 s.
- Ordem das verificações:
  1. Origem fora da allowlist → 403. CORS com a origem exata (nunca `*`) e `Vary: Origin`.
  2. OPTIONS → 204. Método diferente de POST → 405. Content-Type diferente de JSON → 415.
  3. Ler o corpo como bytes e recusar acima do limite (413), sem confiar no Content-Length. JSON inválido → 400.
  4. Rate limit por IP (cf-connecting-ip / x-forwarded-for), guardando apenas o HMAC-SHA256 do IP.
  5. Anti-bot: honeypot `website` preenchido ou `tempo_ms` < mínimo → responder 201 falso, sem gravar.
  6. Validação no servidor: nome, e-mail, telefone com libphonenumber-js (`npm:libphonenumber-js@1/max`)
     normalizado para E.164, consentimento === true. Erros → 400 com `{ erro, campos: {campo: mensagem} }`.
  7. Rate limit por e-mail (HMAC) e global → 429 com Retry-After.
  8. Insert com service role (somente colunas conhecidas, rastreio só da lista permitida) → 201 `{ ok: true }`.
  9. Qualquer exceção → 500 com mensagem genérica; logar só a mensagem do erro, sem dados pessoais.
- Faça o deploy da função e me mostre a URL dela.

## Etapa 3 — Front-end (js/contato.js + HTML do formulário)
- Formulário acessível: `<label>` em todos os campos, `aria-describedby` com a mensagem de erro de cada um,
  `aria-invalid`, status com `role="status" aria-live="polite"`, `novalidate` e validação própria.
- Se for modal: `<dialog>` com showModal, fechar no X, no Esc e no clique fora; os botões levam o atributo
  `data-abrir-contato` e continuam funcionando como âncora se não houver JS; o link `/#entre-em-contato` abre o modal.
- Telefone: seletor de país (bandeira + DDI, Brasil padrão), máscara BR `(11) 91234-5678`,
  validação de DDD e de 9º dígito para celular.
- Honeypot `website` escondido (fora da tela, tabindex=-1, autocomplete=off) e `tempo_ms` desde a abertura.
- Rastreio: capturar UTMs, gclid, fbclid, referrer externo e landing page; guardar 30 dias no localStorage;
  um novo acesso com UTM substitui o anterior, e um acesso sem UTM não apaga a origem paga já salva.
- Envio: `fetch(ENDPOINT, POST JSON)`, botão desabilitado e mostrando "Enviando…", tratar 201, 400 (marcar campos),
  429, outros erros e falta de conexão com mensagens claras em português. Limpar o formulário no sucesso.
- Script externo com `defer` (sem JS inline, por causa da CSP).

## Etapa 4 — Hospedagem e cabeçalhos
- `_headers` na pasta publicada com: X-Content-Type-Options, X-Frame-Options DENY, Referrer-Policy,
  Permissions-Policy, HSTS e uma CSP com `connect-src 'self' https://<ref-do-projeto>.supabase.co`
  e `script-src 'self'`.
- Para Workers, `wrangler.jsonc` com `assets.directory` apontando para a pasta do site e
  `not_found_handling: "404-page"`. Para Pages, o mesmo diretório publicado.
- Depois do deploy, confira que TODA URL de onde o site é servido (workers.dev, pages.dev, domínio próprio)
  está na allowlist da função. Esse é o erro mais comum: o formulário funciona no localhost e dá 403 em produção.

## Etapa 5 — Testes (mostre a evidência de cada um)
1. Local: abrir o site no navegador, enviar um lead válido e conferir a linha nova em `public.leads`
   (telefone em E.164, UTMs preenchidas quando a URL tem `?utm_source=teste`).
2. Validação: e-mail inválido, telefone inválido e consentimento desmarcado mostram erro no campo certo.
3. Segurança (via curl ou fetch):
   - Origin não permitida → 403
   - GET → 405; corpo > 4 KB → 413; JSON quebrado → 400
   - honeypot preenchido → 201 e nada gravado
   - 6 envios seguidos do mesmo IP → 429
   - com a anon key, `select` e `insert` direto em `/rest/v1/leads` → negados
4. Produção: repetir o teste 1 na URL publicada e confirmar que não há erro de CSP nem de CORS no console.
5. Apague as linhas de teste do banco no fim (me pergunte antes).

## Entrega
- Commits pequenos, em português, numa branch `feat/formulario-contato`.
- Resumo final com: URL da função, URLs na allowlist, como ver os leads no painel do Supabase
  (Table Editor → leads) e o que falta (por exemplo, adicionar o domínio próprio quando for comprado).
```

---

## Checklist rápido ao reaproveitar em outro cliente

- [ ] Trocar o `ENDPOINT` em `contato.js` pelo ref do novo projeto Supabase
- [ ] Trocar o ref do Supabase no `connect-src` da CSP em `_headers`
- [ ] Trocar `project_id` em `supabase/config.toml`
- [ ] Atualizar `ORIGENS_PERMITIDAS` / `ORIGENS_REGEX` com os domínios do novo site
- [ ] Ajustar textos (consentimento, sucesso) e o nome do cliente
- [ ] Ao ligar o domínio próprio: adicionar na allowlist, fazer o deploy da função de novo e testar
