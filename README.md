# Painel de Atendimentos — v1

Site simples pra registrar os atendimentos (diagnóstico, orçamento, em execução, concluído).
Sem backend, sem custo — os dados ficam salvos no navegador do aparelho que você usar (localStorage).

## Como colocar no ar na Vercel (passo a passo, sem precisar saber programar)

### Opção 1 — pelo site da Vercel (mais fácil)
1. Crie uma conta em https://vercel.com (dá pra entrar com o GitHub ou com e-mail/Google).
2. Depois de logar, clique em **"Add New" → "Project"**.
3. Escolha a opção de **importar uma pasta / fazer upload** (ou "Deploy" arrastando a pasta `gestao-tecnico` inteira).
4. A Vercel detecta sozinha que é um site estático (por causa do `index.html`) — não precisa configurar nada, só clicar em **Deploy**.
5. Em 1 minuto ela te dá um link tipo `seu-projeto.vercel.app`. Esse já é o link que você pode salvar na tela inicial do celular como se fosse um app.

### Opção 2 — via GitHub (recomendado pra ir crescendo o site com o tempo)
1. Crie um repositório novo no GitHub (ex: `gestao-tecnico`).
2. Suba os arquivos desta pasta pra esse repositório.
3. Na Vercel, clique em **"Add New" → "Project"** e conecte sua conta do GitHub.
4. Selecione o repositório `gestao-tecnico` e clique em **Deploy**.
5. A partir de agora, toda vez que você (ou eu, te ajudando) atualizar o código no GitHub, a Vercel atualiza o site sozinha.

## Sobre os dados
Hoje os dados ficam salvos só no navegador do aparelho usado (não sincroniza entre celular e computador, por exemplo).
Isso é de propósito pra v1 — simples e sem custo. Quando a rotina de uso estiver validada, o próximo passo é
ligar um banco de dados de verdade (ex: Supabase, gratuito no plano inicial) pra sincronizar entre todos os seus aparelhos
e nunca perder os dados se limpar o navegador.

## Próximas abas já deixadas prontas na estrutura
- Financeiro
- Agenda
- Estudos

Cada uma já tem um espaço reservado no menu superior, só falta construir o conteúdo — vamos fazer isso aos poucos.
