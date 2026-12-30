# Painel de admin Meridian Helm

Página estática (GitHub Pages) que fala diretamente com o Supabase. Login por link mágico; só os emails
autorizados no servidor (`cs-agency admin-autorizar EMAIL`) veem ou mudam alguma coisa.

## Publicar

1. No servidor (com `DATABASE_URL` do Supabase no `.env`): `cs-agency admin-setup` e
   `cs-agency admin-autorizar EMAIL` para cada pessoa.
2. Copiar `config.example.js` para `config.js` e preencher com Supabase → Project Settings → API
   (Project URL e anon public key; a chave anon é pública por natureza).
3. Criar no GitHub um repositório **público** (ex.: `TrueHelm/painel`) e carregar esta pasta (menos o `selar.py`) com o `config.js`.
4. No repositório: Settings → Pages → Deploy from a branch → `main` / root. Fica em
   `https://<conta>.github.io/painel/`.
5. No Supabase → Authentication → URL Configuration: pôr esse endereço em **Site URL** e em **Redirect URLs**.

## O que faz

- Lojas: criar e editar (passwords encriptadas no browser com a chave pública; só o servidor as lê),
  rascunho/automático, pausar, "Testar ligação" e "Correr agora" (o servidor trata os pedidos a cada minuto).
- Atividade: últimos 100 emails tratados, com o texto do cliente e a resposta/rascunho.
- Casos: conversas à espera do Gonçalo e ofertas aceites.
- Casos, pacotes parados: `settings.parcel_notes` = `{"loja": {"#JS1P": {"seen": "2026-12-30", "note": "a 26/11 foi criada a etiqueta e …"}}}`.
  O caso mostra a nota e só o botão que diz a verdade ao cliente. Quando o pacote andar, tira-se a encomenda da lista.
- Visão geral, "Relatório do dia": desenha no browser (`relatorio.js`) a imagem do dia para o post e o story. Só leva números.
- Faturação: emails enviados e casos por loja e mês, com os preços dos planos.
