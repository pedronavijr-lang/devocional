# Diário bíblico: app instalável

App para registrar leituras bíblicas diárias, mensagens de cultos e igrejas, com relatórios mensais e anuais.

**Privacidade:** todos os dados ficam só no aparelho de cada pessoa (no armazenamento do navegador). Nenhum dado é enviado ao servidor. O servidor só entrega os arquivos do app. O backup é um arquivo `.json` que a própria pessoa baixa e guarda.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro |
| `manifest.webmanifest` | Nome, cores e ícones, para ele poder ser instalado |
| `sw.js` | Faz o app funcionar sem internet |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Ícones do app |

Os arquivos precisam ficar todos juntos na raiz do site e ser servidos por **HTTPS**, exigência dos celulares para instalar o app.

## Como colocar no ar de graça

### Opção 1: Netlify Drop (a mais simples, sem programação)
1. Acesse https://app.netlify.com/drop e crie uma conta gratuita.
2. Arraste a pasta `app` inteira para a página.
3. Em segundos você recebe um endereço como `https://nome-aleatorio.netlify.app`. Em *Site configuration → Change site name* você pode trocar o nome, por exemplo para `diario-biblico.netlify.app`.

### Opção 2: GitHub Pages
1. Crie uma conta em https://github.com e um repositório novo (por exemplo, `diario-biblico`).
2. Clique em *Add file → Upload files* e envie o conteúdo da pasta `app` (o `index.html` deve ficar na raiz do repositório).
3. Vá em *Settings → Pages*, escolha a branch `main` e salve.
4. O endereço será `https://SEU-USUARIO.github.io/diario-biblico/`.

## Como as pessoas instalam

Envie o link. Na primeira vez:
- **Android (Chrome):** botão "Instalar app" no topo do app, ou menu ⋮ → "Instalar app".
- **iPhone (Safari):** botão Compartilhar → "Adicionar à Tela de Início".

O app ganha ícone próprio, abre em tela cheia e funciona sem internet.

## Atualizar o app depois

1. Envie o novo `index.html` (Netlify: arraste a pasta de novo em *Deploys*; GitHub: faça upload por cima).
2. Em `sw.js`, troque `diario-biblico-v1` por `diario-biblico-v2` (e assim por diante). Isso faz os celulares baixarem a nova versão.

Os dados das pessoas **não** são apagados nas atualizações. Não altere a chave `diarioBiblico.v1` dentro do `index.html`, porque é ela que guarda os dados.

## Cuidados para quem usa

- Se a pessoa limpar os dados do navegador ou desinstalar o app, os registros são apagados. Por isso existe a aba **Backup**.
- Para trocar de celular: em **Backup**, toque em "Baixar backup" (ou "Enviar backup…"), passe o arquivo para o celular novo e use "Restaurar backup".
- No iPhone, o Safari pode apagar dados de sites que ficam muitas semanas sem uso. Instalado na tela de início, isso não acontece, mas o backup continua sendo recomendado.

## Testar no computador

Com Python instalado, rode na pasta `app`:

```
python -m http.server 8000
```

Depois abra http://localhost:8000.
