# PhantomSOC — Intelligence Platform (local)

Interface única em HTML/CSS/JavaScript para operações de SOC em modo **totalmente local**: dados de clientes, eventos e chamados ficam no **`localStorage`** do seu navegador; nada é gravado em um servidor próprio.

## Como abrir

1. Abra `PhantomSOC.html` no navegador (Chrome, Edge ou Firefox recente).
2. Para **investigações OSINT** que chamam APIs públicas (por exemplo `ip-api.com`) e para a **API Anthropic**, o ideal é servir o arquivo por um servidor HTTP **local**, porque:
   - Abrir como `file://` pode bloquear ou limitar requisições (**CORS**).
   - A API Anthropic não autoriza chamadas diretas do navegador em todos os cenários.

### Servidor HTTP simples

O arquivo HTML fica em **`PhantomSOC/PhantomSOC.html`**. Se você iniciar o servidor na pasta **pai** (`Phantom_`), a URL correta é:

**`http://localhost:8080/PhantomSOC/PhantomSOC.html`**

Ou abra apenas **`http://localhost:8080/`** — um `index.html` na raiz redireciona para o app.

Se preferir, suba o servidor **dentro** da pasta `PhantomSOC` e use `http://localhost:8080/PhantomSOC.html`.

```bash
# Na raiz Phantom_
cd G:\Phantom_
python -m http.server 8080

# Ou direto na pasta do app
cd G:\Phantom_\PhantomSOC
python -m http.server 8080
```

Alternativas: `npx serve`, ou “Live Server” no VS Code/Cursor apontando para `PhantomSOC/`.

## Fluxo operacional sugerido

1. **Cadastrar clientes** em **Eventos** → painel **Clientes** (nome livre).
2. **Enriquecer Alerta**: preencher título, indicadores (IP, email, etc.), escolher **Cliente** e **Analista**, executar enriquecimento (simulação de passos + chamada à IA).
3. **Salvar como chamado (SOC)**: gera um ID `SOC-xxxx`, grava um **evento** ligado ao cliente e atualiza a **passagem de turno**.
4. **Passagem de turno**: texto agrupado por cliente com todos os chamados (`SOC-*`), prioridade e status — use **Copiar texto** para colar em e-mail, Teams ou documento da equipe seguinte.

## Chave da API Anthropic (IA)

- Clique em **API** no cabeçalho e cole sua **x-api-key**. Ela é armazenada apenas em `localStorage` neste navegador.
- Sem chave, as funções de IA mostram um aviso e continuam disponíveis as partes que não dependem da API (tabelas, cópias, IP lookup via ip-api, etc.).
- Modelo configurado no código: `claude-sonnet-4-20250514` (ajuste no arquivo se a Anthropic migrar versões).

## O que é persistido localmente

| Chave `localStorage` | Conteúdo |
|------------------------|----------|
| `phantom_soc_clients` | Lista de clientes `{ id, name }` |
| `phantom_soc_events` | Eventos/chamados `{ socId, clientId, title, assignee, priority, status, … }` |
| `phantom_soc_queries` | Contador de consultas OSINT (incrementa em várias ações) |
| `phantom_anthropic_key` | Chave Anthropic (opcional) |

Para **resetar** tudo: limpe os dados do site nas configurações do navegador para `localhost` ou use as ferramentas de desenvolvedor → Application → Local Storage.

## Limitações e melhorias futuras

- **CORS**: se a IA falhar só no navegador, confirme que está usando `http://localhost` e não `file://`.
- **Threat feeds / VirusTotal na interface**: parte da UI é demonstrativa; integrações reais exigiriam chaves por serviço e tratamento de erros por endpoint.
- **Exportação**: hoje há cópia para clipboard; export JSON/CSV pode ser um próximo passo.
- **Um usuário por navegador**: não há sincronização entre PCs.

## Sugestões de melhoria (produto)

- Exportar/importar backup JSON dos dados locais.
- Status editável na tabela de eventos (dropdown Aberto / Análise / Fechado).
- Campo “notas de turno” livre anexado ao texto de passagem de turno.
- Atalhos de teclado globais para alternar vistas.

---

Versão descrita neste README corresponde ao arquivo `PhantomSOC.html` incluído nesta pasta.
