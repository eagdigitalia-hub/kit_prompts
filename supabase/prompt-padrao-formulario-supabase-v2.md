# Prompt padrão: formulário do site → Supabase (v2, resumido)

Versão curta da v1. O pedido principal aparece no começo e é repetido no fim, para a IA não perder o objetivo no meio de tantos detalhes.

**Como usar:** preencha os campos `{{ }}` e cole numa sessão do Claude Code aberta na pasta do site.

---

```text
OBJETIVO: ligar o formulário de contato deste site a uma tabela no Supabase, passando por uma
Edge Function protegida, publicar e provar com testes que funciona e que está seguro.
Primeiro leia o projeto e me mostre um plano curto. Peça confirmação antes de criar projeto,
aplicar migration, fazer deploy ou apagar dados.

DADOS
- Cliente: {{NOME}} | Pasta do site: {{./site}}
- Projeto Supabase: {{ID ou "criar novo, região sa-east-1"}}
- Hospedagem: {{Cloudflare Workers/Pages}}, projeto {{nome-do-site}} | Domínio: {{https://www.dominio.com.br ou "ainda não tem"}}
- Campos: {{nome, e-mail, telefone com país, consentimento LGPD}} + {{extras}}
- Texto do consentimento: {{...}} | Mensagem de sucesso: {{...}}

REGRAS QUE NÃO PODEM SER QUEBRADAS
- Fluxo: site → POST JSON → Edge Function → insert com service role → tabela.
- O site nunca acessa a tabela direto (sem anon key, sem supabase-js no front).
- Nenhuma chave secreta no repositório.

O QUE FAZER
1. Banco (migration): tabela `leads` com CHECKs nos campos, telefone em E.164, `consentimento_em`,
   UTMs/gclid/fbclid/referrer/landing_page. RLS ligado e forçado, sem policies, `revoke all` de anon e authenticated.
   Rate limit com tabela própria + função security definer, e limpeza diária via pg_cron. Rodar os advisors.
2. Edge Function `enviar-contato` (verify_jwt = false), nesta ordem: allowlist de origens (workers.dev,
   pages.dev + prévias, domínio próprio, localhost) com CORS sem `*` → só POST JSON até 4 KB →
   rate limit por IP (guardando só o HMAC) → honeypot e tempo mínimo de 2 s (devolve 201 falso) →
   validação no servidor com libphonenumber-js → limite por e-mail e global → insert → erro 500 genérico.
3. Front (`js/contato.js`, script externo): formulário acessível, telefone com país e máscara BR,
   honeypot, captura de UTMs por 30 dias, mensagens claras para 201/400/429/erro/sem conexão.
4. Hospedagem: `_headers` com CSP liberando só `https://<ref>.supabase.co` no connect-src, e publicar o site.
   Garantir que toda URL publicada esteja na allowlist da função.
5. Testes com evidência: lead válido gravado; erros de campo; 403 (origem), 405, 413, 429; honeypot não grava;
   anon key não lê nem grava em `leads`; envio funcionando na URL publicada, sem erro de CORS/CSP.

ENTREGA: commits em português na branch `feat/formulario-contato` e um resumo com a URL da função,
as origens permitidas e como ver os leads no painel.

LEMBRE O OBJETIVO: o formulário deste site precisa gravar no Supabase só através da Edge Function protegida,
estar publicado e ter os testes acima provando que funciona e é seguro. Não encerre sem cumprir isso.
```
