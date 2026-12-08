# LP — Teste da queda de cabelo (Instituto Mariotto Murta, SP e RJ)

Página estática (`index.html`, sem framework) com quiz de 6 passos, uma pergunta por tela, com ilustrações próprias, que manda a pessoa ao WhatsApp da unidade escolhida, com as respostas na mensagem.

## Configurar
Tudo fica no objeto `CONFIG` no fim do `index.html`:
- `brand`: nome mostrado no topo e no rodapé (o título da página não leva marca).
- `pixelId`: ID do Pixel da Meta. Vazio = Pixel não carrega. Só carrega depois que a pessoa aceita os cookies.
- `units[]`: `whats` (DDD + número, só dígitos), `phone`, `addr`, `crm`, `rqe`.
- Logo em `img/logo-dark.webp` (versão escura do logo do site mariottomurta).

## Eventos do Pixel
- `QuizStep` (custom) a cada resposta: `{step, answer}`
- `Lead` no envio do formulário: `{content_name:'teste-calvicie', content_category:<cidade>, status:<tipo>}`
- `WhatsAppClick` (custom) no botão final

## UTMs
`utm_campaign` e `utm_content` são guardados e vão no fim da mensagem do WhatsApp como `[ref Campanha-Anuncio]`, para saber qual anúncio trouxe o contato.

## Regras (CFM)
Sem antes e depois, sem promessa de resultado. Prazo só como "a partir de 3 meses" e com "varia de pessoa para pessoa". O resultado do teste diz que não é diagnóstico.

## Licenças

Ícones de homem e mulher: [Material Symbols](https://fonts.google.com/icons) (Google, Apache 2.0).
