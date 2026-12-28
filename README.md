# Simulador de custos do WhatsApp API 2026

Calculadora para empresas brasileiras que usam a API do WhatsApp estimarem quanto a fatura da Meta vai subir com as novas regras de cobrança do segundo semestre de 2026. Você informa os volumes de mensagens da operação e vê a fatura de hoje, a de agosto/setembro e a de outubro em diante, lado a lado. Feito pela [Playbook Lab](https://www.linkedin.com/in/victorzbaggio/).

![Página inicial do simulador](docs/images/hero.png)

[![HTML5](https://img.shields.io/badge/HTML5-página%20única-E34F26?logo=html5&logoColor=white)](index.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)](index.html)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Deploy na Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)](https://calculadora-whastapp.vercel.app)

**Acesse:** https://calculadora-whastapp.vercel.app

## Veja funcionando

Arrastando os volumes de atendimento, Meta Business Agent, marketing e anúncios: as três faturas (hoje, ago–set e a partir de outubro) e o detalhamento por categoria são recalculados na hora.

![Simulação ao vivo: sliders mudando os volumes e a fatura recalculando](docs/images/gifs/simulacao.gif)

## O que muda em 2026

O simulador segue o calendário publicado pela Meta:

| Data | Mudança |
| --- | --- |
| 01/07/2026 | Lançamento da Meta Business Agent Platform (IA nativa da Meta via API) |
| 01/08/2026 | O Meta Business Agent passa a ser cobrado por token (US$ 2,00 por 1 milhão de tokens) |
| 01/10/2026 | Mensagens de serviço e utilities dentro da janela de 24h passam a ser cobradas por mensagem |

## O que faz

- **Calculadora em três passos**, com slider e campo numérico para cada volume:
  1. **Atendimento:** respostas por humano ou IA de terceiros, respostas pelo Meta Business Agent e, opcionalmente, o custo por mensagem da sua IA.
  2. **Notificações:** campanhas de marketing, utilities fora e dentro da janela de 24h e códigos de verificação (OTP).
  3. **Origem do tráfego e financeiro:** fatia de conversas vindas de anúncio Click-to-WhatsApp (janela gratuita de 72h), câmbio US$ → R$ e markup do provedor (BSP).
- **Fatura por período, recalculada na hora:** hoje (jul/26), ago–set/26 e a partir de out/26, em reais e em dólar, com o número de mensagens cobradas e o aumento mensal estimado.
- **Detalhamento por categoria** (marketing, utility, serviço, authentication, markup e tokens do MBA), marcando o que passa a ser cobrado em outubro.
- **Regras da Meta aplicadas no cálculo:** tiers de volume só para utility e authentication, marketing sempre cobrado, cobrança única por mensagem (ou serviço, ou token do MBA), janela FEP de 72h gratuita para entrega, e markup do BSP fora dos tokens do MBA.
- **Relatório para PDF:** ao imprimir a página (Ctrl+P → Salvar como PDF) sai um relatório completo com os parâmetros informados, as tarifas aplicadas, a fatura de cada período, um comparativo entre atendimento humano, IA de terceiros e Meta Business Agent, estratégias para reduzir a conta e as fontes oficiais.
- **Perguntas frequentes** sobre as novas regras (janela de 24h, janela de 72h, tiers, fatura em reais, markup do BSP).

## Telas

| Calculadora e fatura em tempo real | Relatório gerado na impressão |
| --- | --- |
| ![Calculadora](docs/images/calculadora.png) | ![Relatório em PDF](docs/images/relatorio-pdf.png) |

![Perguntas frequentes](docs/images/perguntas-frequentes.png)

<p>
  <img src="docs/images/mobile-inicio.png" alt="Início no celular" width="260" />
  &nbsp;&nbsp;
  <img src="docs/images/mobile-fatura.png" alt="Fatura por período no celular" width="260" />
</p>

## Tarifas usadas

Tarifas de referência do Brasil (destinatário +55), conferidas na documentação oficial da Meta em 02/07/2026:

| Categoria | Tarifa |
| --- | --- |
| Marketing (sem tiers) | US$ 0,0625 por mensagem |
| Utility, tier 1 (até 1.000 msgs/mês) | US$ 0,0068 |
| Utility, tier 2+ (piso conservador) | US$ 0,0065 |
| Authentication | US$ 0,0068 |
| Serviço a partir de 01/10/2026 (sem tiers) | US$ 0,0068 |
| Meta Business Agent | US$ 2,00 por 1M de tokens |

A Meta publica as tarifas finais de outubro até 01/09/2026. As tarifas ficam no objeto `R`, no começo do `<script>` do `index.html`, então dá para atualizar quando saírem. O valor da página é uma estimativa e não substitui a fatura oficial.

Fontes:

- [Pricing on the WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- [Upcoming pricing updates (non-template messages)](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages)
- [Meta Business Agent Platform overview](https://developers.facebook.com/documentation/meta-business-agent/overview)
- [WhatsApp Business Platform pricing](https://business.whatsapp.com/products/platform-pricing)

## Stack e estrutura

Página estática, sem build e sem dependências para instalar.

```text
index.html             página inteira: HTML, CSS do Tailwind já compilado, cálculo em JavaScript puro e estilos de impressão do relatório
playbooklab-logo.svg   logo usada no cabeçalho
docs/images/           prints deste README
```

As fontes (Sora, Instrument Sans e IBM Plex Mono) vêm do Google Fonts.

## Como rodar localmente

Abra o `index.html` direto no navegador, ou sirva a pasta com qualquer servidor estático:

```bash
npx serve .
# ou
python -m http.server 8000
```

## Deploy

Publicado na Vercel como site estático a partir do branch `main`: https://calculadora-whastapp.vercel.app
