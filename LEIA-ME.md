# Meus Gastos (PWA)

## 1. Publicar no GitHub Pages (grátis)
1. Crie um repositório público no GitHub chamado `gastos`.
2. Em **Add file → Upload files**, arraste todos os arquivos desta pasta (menos este LEIA-ME, se quiser) e faça o commit.
3. Vá em **Settings → Pages**, em *Source* escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em 1 ou 2 minutos o app fica em `https://SEU-USUARIO.github.io/gastos/`.

## 2. Instalar no iPhone
1. Abra o link no **Safari**.
2. Toque em **Compartilhar → Adicionar à Tela de Início**.
3. Abra sempre pelo ícone. Os dados do ícone ficam separados dos dados do Safari.

## 3. Atalho do Apple Pay
1. App **Atalhos → Automação → +** e escolha **Carteira** (ou **Transação**).
2. Selecione seus cartões e marque **Executar Imediatamente**.
3. Nova automação em branco com 2 ações:
   - **Texto**: linha 1 = *Entrada do Atalho → Valor*, linha 2 = *Entrada do Atalho → Comerciante*
   - **Copiar para Área de Transferência**
4. Depois de pagar, abra o app e toque em **Colar do Apple Pay** (o iPhone mostra o botão "Colar", toque nele).
   Valor e loja entram sozinhos. Se a loja já foi usada antes, a categoria vem marcada.

## Atualizar o app
Suba os arquivos novos e troque `gastos-v1` por `gastos-v2` no `sw.js`. Os dados no iPhone não se perdem.

## Backup
Os dados ficam só no iPhone. Use **Exportar** de vez em quando (salve em Arquivos ou iCloud Drive).
