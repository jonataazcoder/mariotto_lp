# LP — Teste da queda de cabelo

Página estática (`index.html`, sem framework) com quiz de 5 passos que manda a pessoa ao WhatsApp da unidade escolhida, com as respostas na mensagem.

## Configurar
Tudo fica no objeto `CONFIG` no fim do `index.html`:
- `brand`: nome mostrado no topo e no rodapé (o título da página não leva marca).
- `pixelId`: ID do Pixel da Meta. Vazio = Pixel não carrega. Só carrega depois que a pessoa aceita os cookies.
- `cities[]`: `whats` (DDD + número, só dígitos), `crm`, `rqe`, `doctor` (enquanto começar com "TODO", o nome não aparece).

## Eventos do Pixel
- `QuizStep` (custom) a cada resposta: `{step, answer}`
- `Lead` no envio do formulário: `{content_name:'teste-calvicie', content_category:<cidade>, status:<tipo>}`
- `WhatsAppClick` (custom) no botão final

## UTMs
`utm_campaign` e `utm_content` são guardados e vão no fim da mensagem do WhatsApp como `[ref Campanha-Anuncio]`, para saber qual anúncio trouxe o contato.

## Regras (CFM)
Sem antes e depois, sem promessa de resultado. Prazo só como "a partir de 3 meses" e com "varia de pessoa para pessoa". O resultado do teste diz que não é diagnóstico.
