# Meu Financeiro — publicação no Vercel

## Conteúdo
- `index.html`: aplicação financeira com Supabase
- `vercel.json`: configuração de hospedagem estática no Vercel

## Publicar pelo painel do Vercel (recomendado)
1. Extraia o arquivo ZIP.
2. Crie um repositório no GitHub e envie `index.html` e `vercel.json` para a raiz do repositório.
3. No Vercel, clique em **Add New > Project**.
4. Importe o repositório do GitHub.
5. Em **Framework Preset**, selecione **Other**.
6. Deixe Build Command e Output Directory vazios (site estático).
7. Clique em **Deploy**.
8. O Vercel fornecerá um endereço `*.vercel.app` para abrir no computador e celular.

## Supabase
O projeto já está configurado com a Project URL e a publishable key informadas na conversa.
A tabela `public.finance_data` e as políticas RLS precisam existir no Supabase.
A aplicação usa autenticação Supabase. Após autenticar uma vez no dispositivo, a sessão fica salva no navegador; ao abrir novamente, a aplicação tenta entrar diretamente no portal.

## Importante
- Não publique nem compartilhe a senha do banco ou uma chave `sb_secret`.
- Como a senha PostgreSQL foi compartilhada anteriormente na conversa, redefina-a no painel do Supabase.
- Faça backup JSON antes de importar/substituir dados.
- O site precisa de internet para sincronizar com o Supabase.
