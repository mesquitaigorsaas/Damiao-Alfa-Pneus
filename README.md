# Landing Page — Damião Alfa Pneus (Alfenas/MG)

Página única (HTML + CSS + JS puro, sem dependências) para apresentar a Damião Alfa Pneus e
transformar visita em agendamento ou orçamento no WhatsApp.

## Dados reais usados (levantados em 30/11/2026)

| Item | Valor | Fonte |
|------|-------|-------|
| Razão social | Damião Alfa Pneus Centro Automotivo Ltda · CNPJ 22.149.488/0001-56 | cnpj.biz |
| Abertura | 08/07/1986 | cnpj.biz |
| Loja 1 | Av. Lincoln Westin da Silveira, 641 · Jardim São Lucas · 37132-194 · (35) 3291-4040 | Google, Achei Alfenas, ClickDisk |
| Loja 2 | Damião Thaily Alfa Pneus · Av. Governador Valadares, 997 · Jardim São Carlos · 37137-158 · (35) 3292-4474 | Google |
| WhatsApp | (35) 98871-7282 | Facebook, Achei Alfenas, ClickDisk |
| Horário (as duas) | Seg a sex 8h–18h · Sáb 8h–12h | Google |
| Notas Google | Loja 1: 4,8 (171) · Loja 2: 5,0 (17) | Google Maps |
| Bio | "Especialistas em estabilidade e segurança" | Instagram @damiaoalfapneus |
| Serviços | pneus, alinhamento, balanceamento, suspensão, freios, baterias, óleo, revisão +80 itens, embreagem, correias, escapamento, ar-condicionado, injeção, radiador | ClickDisk, Achei Alfenas, Instagram |
| Pagamento | crédito, débito, NFC | Google |

As duas frases de avaliação na página foram copiadas do Google Maps.

## Diferenciais da página (para a apresentação de venda)

1. **Roda 3D animada** que gira mais rápido quando a pessoa rola a página.
2. **"Aberto agora" ao vivo**, calculado pelo horário de Brasília.
3. **Diagnóstico rápido**: a pessoa toca no sintoma e vê o serviço indicado, com a mensagem pronta para o WhatsApp.
4. **Calculadora de medidas de pneu**: compara a medida original com a nova e mostra diâmetro, diferença em % e erro do velocímetro.
5. **Agendamento**: loja, serviço, dia e período. Bloqueia domingo e manda tudo formatado no WhatsApp.
6. **Abas das duas lojas** com mapa, rota, telefone e formas de pagamento.
7. SEO local com JSON-LD `TireShop` das duas lojas (nota, horário, endereço, geolocalização).

## Próxima fase (banco de dados)

O formulário de agendamento já coleta os campos de uma tabela de agendamentos
(`loja, nome, carro, servico, dia, periodo, obs`). Para ligar ao banco, basta trocar o
`abrirZap(...)` do submit em `#form-ag` por um `insert` (por exemplo no Supabase) e criar um
painel para a loja confirmar os horários.

## Confirmar com o cliente antes de publicar

1. Se o WhatsApp (35) 98871-7282 atende as **duas** lojas (a Loja 2 só tem telefone fixo público).
2. **Logo**: `assets/logo.png` é o arquivo original; o site usa `assets/logo-transparente.png` (sem fundo, margens cortadas) no topo, em destaque no início da página e no rodapé.
3. **Fotos reais** das lojas e da equipe deixam a página ainda mais forte.
4. **E-mail** alfapneusmg@hotmail.com (citado no Facebook e no Portal da Transparência).
5. **Domínio**: troque `damiaoalfapneus.com.br` no canonical e nas tags `og:`.
6. **og:image** 1200x630 para o link ficar bonito quando compartilhado.

## Cores

Tiradas da logo: azul-marinho `#1F3D6A`, vermelho `#E3161C` e fundo prata em degradê
(`--silver`, igual ao fundo da logo). Títulos em **Archivo** e texto em **Inter**.
O bloco "TEMA PRATA" no fim do CSS concentra os ajustes de cor.

## Rastreamento

`track()` dispara para GA4, Meta Pixel e GTM se estiverem no `<head>`
(`hero_zap`, `diag_freio`, `calc_zap`, `form_agendar`, `loja_rota`…).
