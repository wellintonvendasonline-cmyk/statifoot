# ⚽ Statifoot

**Statifoot** é um app de previsões e estatísticas de futebol em tempo real com IA (Google Gemini).

## Funcionalidades
- 🎯 Previsões de gols, BTTS e vencedor para 35+ ligas
- 📊 Estatísticas ao vivo (finalizações, desarmes, escanteios, posse)
- 🚩 Mercado de escanteios e finalizações com barra de progresso
- 👤 Mercados por jogador (chutes, desarmes, escanteios provocados)
- 🏆 Top 5 Rankings: Finalizações, Desarmes, Times + e - Escanteios
- 🔄 Atualização automática a cada 2 minutos

## Deploy gratuito no Render

### 1. Variáveis de ambiente obrigatórias
| Variável | Valor |
|----------|-------|
| `GEMINI_API_KEY` | Sua chave do Google AI Studio |

### 2. Configuração no Render
| Campo | Valor |
|-------|-------|
| Build Command | `npm install` |
| Start Command | `node server.js` |
| Plan | Free |

### 3. Testar
Acesse `/debug` para verificar se a chave está funcionando.

## Tecnologias
- Node.js + Express
- Google Gemini AI (grátis)
- React 18 via CDN
- Render.com (hospedagem gratuita)
