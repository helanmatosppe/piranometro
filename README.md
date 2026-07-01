# Estação Solarimétrica — UFRJ Macaé

Painel web (dashboard) para monitoramento de uma **estação solarimétrica**
baseada em piranômetro, instalada na UFRJ Macaé. Exibe as leituras de irradiância
solar em tempo quase real, com gráficos e indicadores de status do dispositivo.

## Como funciona

- **Página única** (`index.html`), sem build — abre direto no navegador.
- Lê os dados de um projeto **Supabase** via API REST (chave pública `anon`).
- Atualiza automaticamente **a cada 60 segundos**.
- Gráficos renderizados com [Chart.js](https://www.chartjs.org/) (via CDN).
- Espera **1440 leituras/dia** (1 leitura por minuto) do dispositivo
  `piranometro_ufrj_macae`.

## Como usar

Basta abrir o `index.html` em um navegador, ou servir localmente:

```bash
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

Para publicar como site estático, qualquer hospedagem de arquivos estáticos
serve (GitHub Pages, Vercel, Netlify).

## Configuração

As constantes ficam no topo do bloco `<script>` em `index.html`:

| Constante            | Descrição                                   |
| -------------------- | ------------------------------------------- |
| `SUPABASE_URL`       | URL do projeto Supabase                     |
| `SUPABASE_ANON_KEY`  | Chave pública (anon) do Supabase            |
| `DEVICE_ID`          | Identificador do dispositivo/estação        |
| `EXPECTED_PER_DAY`   | Leituras esperadas por dia (1440 = 1/min)   |

> ⚠️ **Segurança:** a `SUPABASE_ANON_KEY` é pública por design (uso no navegador),
> mas isso só é seguro com **Row Level Security (RLS)** ativado nas tabelas do
> Supabase. Confirme que o RLS está habilitado.

## Contexto

Projeto de apoio à pesquisa de mestrado (PPE/UFRJ).
