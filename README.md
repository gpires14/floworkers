# Floworkers

SaaS de automação para afiliados de Shopee, Amazon e Mercado Livre. Cada cliente conecta os próprios números de WhatsApp e as próprias contas de afiliado, monta campanhas em poucos cliques e acompanha a comissão.

**[floworkers.tech](https://floworkers.tech)**

> Este repositório apresenta o projeto. O código-fonte é privado.

## O que a plataforma faz

1. **Coleta** ofertas nas três plataformas.
2. **Valida o desconto real.** O preço "de" anunciado pela loja é ignorado: cada oferta é comparada com um histórico de preços que a própria plataforma acumula.
3. **Gera o link de afiliado** só para as ofertas aprovadas, com a conta de afiliado escolhida em cada campanha.
4. **Publica** nos grupos de WhatsApp do cliente, no horário da agenda de cada grupo, com o melhor cupom aplicável.
5. **Atribui a comissão** de volta a cada par campanha × grupo, por meio de um `sub_id` que viaja dentro do link.

## Arquitetura

```
Painel (React, Vercel) ──HTTPS──► API (Fastify)
                                     │
                                     ▼
                       PostgreSQL (Supabase): fonte da verdade
                          ▲                        ▲
                  workers 1..N                 scraper central
        sessões de WhatsApp, envio,     lê cada vitrine uma vez
        curadoria das contas            para todas as contas
Mercado Pago ──webhook──► API (assinaturas)
```

| Processo | Responsabilidade | Escala |
|---|---|---|
| API | rotas do painel, assinatura, webhook de pagamento | 1 |
| Worker | sessões de WhatsApp, coleta, curadoria e envio das contas que assumiu | N |
| Scraper | leitura central das vitrines, uma vez para todas as contas | 1 ativo + reserva |

## Decisões técnicas

- **Nenhum estado só em memória.** Cada conta pertence a um worker por meio de um *lease* no Postgres, renovado a cada 5 s. Se um worker cai, outro assume a conta em até 1 minuto, sem novo QR code, porque a sessão do WhatsApp fica cifrada no banco.
- **Coleta ancorada no horário de envio.** Em vez de só coletar a cada N horas, a plataforma coleta minutos antes de cada horário vago, para que o preço da mensagem seja o preço da página.
- **Checagem final no instante do envio.** A fila é só uma proposta: antes de sair, cada mensagem é revalidada (a oferta ainda existe? ainda é promoção pelo preço de agora?) e a legenda é remontada com o preço e o cupom atuais.
- **Funil de coleta observável.** Cada ciclo grava quantas ofertas entraram, quantas foram aprovadas e em que etapa as outras pararam, o que permite diagnosticar pelo painel por que um grupo recebeu menos mensagens.
- **Anti-ban no caminho de envio:** janela de horário, intervalos aleatórios, teto diário por grupo, rotação de modelos de mensagem e bloqueio de produtos parecidos em sequência.

## Stack

TypeScript · Node.js · Fastify · PostgreSQL (Supabase) · React · Playwright · Docker · Vercel · Mercado Pago · Vitest
