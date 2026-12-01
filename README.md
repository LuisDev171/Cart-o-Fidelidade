# Cartão Fidelidade

Cartão fidelidade digital para pequenos negócios (açaíteria, hamburgueria, barbearia, cafeteria, salão).
O dono carimba pelo celular, acompanha os clientes e entrega o brinde. Funciona como aplicativo instalado (PWA), **sem internet** e **sem cadastro**.

## O que ele faz

- **Painel:** clientes no programa, carimbos do dia, brindes entregues, quem está quase lá e quem já pode ganhar o brinde.
- **Clientes:** busca por nome ou WhatsApp e carimbo com **um toque** no botão **+**.
- **Cartão animado:** o carimbo "bate" no cartão, e ao completar o brinde é liberado, com confete.
- **Resgate:** entrega o brinde e zera o cartão. Também tem **Desfazer** para corrigir um carimbo.
- **Cartão do cliente por WhatsApp:** gera um link com o cartão atualizado. O cliente abre no celular, sem instalar nada.
- **Ajustes:** nome da loja, quantidade de carimbos (3 a 20), brinde, símbolo do carimbo e WhatsApp da loja, com pré-visualização.
- **Backup:** baixa e restaura os dados em um arquivo.
- Modo escuro automático e interface pensada para o toque no celular.

## Como funciona o link do cliente

O estado do cartão (loja, nome, carimbos, brinde) vai codificado no próprio link (`?c=...`).
Por isso o cliente vê o cartão sem precisar de servidor ou login. A cada novo carimbo, a loja pode reenviar o link atualizado.

## Como usar

1. Abra o `index.html` (ou o link do site publicado) no celular.
2. Em **Ajustes**, configure a loja e toque em **Apagar dados de exemplo**.
3. Cadastre os clientes em **Clientes → Novo cliente** e comece a carimbar.
4. Para instalar: no Chrome, menu ⋮ → **Instalar app**; no iPhone, Compartilhar → **Adicionar à Tela de Início**.

## Publicar grátis no GitHub Pages

Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`. Em 1 ou 2 minutos o link aparece.

## Tecnologia

HTML, CSS e JavaScript puros, sem build. Dados no `localStorage` do aparelho.
Service worker para funcionar offline (ao alterar arquivos, troque a versão em `sw.js`).

## Próximos passos

- Login e banco de dados online (Supabase), para vários aparelhos e para o cliente ver o cartão sempre atualizado.
- QR code do cartão para imprimir no balcão.
- Integração com o Meu Caixa: carimbo automático a cada venda.

---
Feito por **Luis Dev** · (12) 99249-8702 · [@luisrlq171](https://instagram.com/luisrlq171)
