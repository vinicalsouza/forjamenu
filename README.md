# ForjaMenu — Cardápio Digital com Pedido no WhatsApp

> **Nome provisório:** "ForjaMenu" é o nome de trabalho deste produto, pendente de aprovação final e de verificação de conflitos de marca antes de qualquer uso público.

Aplicativo web leve e offline para restaurantes, lanchonetes, pizzarias, marmitas e pequenos negócios de comida montarem seu **cardápio digital** e receberem **pedidos prontos pelo WhatsApp** — sem mensalidade, sem servidor, sem conta e sem depender de internet para funcionar.

## Como funciona
1. **Meu negócio** — você cadastra o nome do negócio e o WhatsApp que vai receber os pedidos.
2. **Cardápio** — você monta categorias (Lanches, Bebidas...) e itens com nome, descrição, preço e foto.
3. **Página do cardápio** — o app gera uma página pronta (arquivo `.html`) para você compartilhar ou hospedar onde quiser. O cliente abre a página, monta o pedido com quantidades, confere o total e toca em **"Enviar pedido no WhatsApp"**: a mensagem chega completa na sua conversa, com itens, subtotais, total, nome e observações do cliente.
4. **Backup** — exporte e importe seus dados em JSON para trocar de aparelho sem perder nada.

## Edições
- **Gratuita** — 1 cardápio, até 2 categorias e 15 itens, tema padrão, selo discreto "Feito com ForjaMenu" na página gerada. Pedido por WhatsApp e backup funcionam normalmente.
- **Completa** (pagamento único) — cardápios, categorias e itens ilimitados, logo e cores da sua marca na página, gerador de QR Code do cardápio e nenhum selo.

As edições são **pacotes separados**: a gratuita simplesmente não contém os recursos da completa (não existe chave nem código de desbloqueio).

## Privacidade
Tudo fica **no seu aparelho** (armazenamento local do navegador). O app não envia dados para nenhum servidor — a única saída externa é o link do WhatsApp que o próprio cliente toca para enviar o pedido.

## Como abrir
Sirva a pasta por qualquer servidor estático (ou abra pelo GitHub Pages) e acesse `index.html` pelo navegador do celular ou do computador. Na primeira visita, o app pode ser instalado na tela inicial (PWA) e passa a funcionar offline.

## Suporte
E-mail: **vinicalmendanha@gmail.com** (atendimento assíncrono, em dias úteis).

---

© 2026 Vinícius Almendanha de Souza / Forja Tech — Todos os Direitos Reservados. Veja `LICENSE.txt`.
