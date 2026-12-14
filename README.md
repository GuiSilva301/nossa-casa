# Nossa Casa · Finanças da casa

Sistema de controle financeiro da casa: fluxo de caixa, contas a pagar e receber, cartões de crédito, dinheiro guardado (caixinhas), orçamento por categoria e relatórios.

- Um único `index.html` (HTML, CSS e JavaScript puros) + `sw.js` (abre sem internet) + `manifest.webmanifest` e ícones (instala como aplicativo no celular).
- Dados no Firebase (Firestore). Só os e-mails liberados em `firestore.rules` conseguem ler e gravar.
- Backup diário no Google Drive pelo script `backup-drive/Codigo.gs` (pasta "Backups - Nossa Casa", guarda 90 dias).
- Tela de resgate: abra o site com `?resgate` no fim do endereço.

## Como colocar no ar (uma vez só)

### 1. Firebase
1. Entre em https://console.firebase.google.com com a **sua** conta Google (a mesma do Drive onde vão ficar os backups) → **Adicionar projeto** → nome `nossa-casa` (pode desligar o Google Analytics).
2. **Build → Authentication → Vamos começar → E-mail/senha → Ativar**.
3. Ainda em Authentication, aba **Usuários → Adicionar usuário**: crie o login do irmão e o da cunhada (e-mail + senha). Se quiser entrar também, crie o seu.
4. **Build → Firestore Database → Criar banco de dados** → local `southamerica-east1 (São Paulo)` → modo de produção.
5. Na aba **Regras** do Firestore, cole o conteúdo de `firestore.rules`, troque os e-mails pelos de vocês e clique em **Publicar**.
6. **Configurações do projeto (engrenagem) → Seus apps → ícone `</>` (Web)** → apelido `site` → Registrar. Copie o bloco `firebaseConfig`.
7. No `index.html`, procure `FIREBASE_CONFIG` (perto do começo do `<script>`) e troque os `COLE_AQUI` pelos valores copiados.
8. Em **Authentication → Configurações → Domínios autorizados**, adicione `guisilva301.github.io`.

### 2. GitHub Pages
1. Crie o repositório `nossa-casa` na conta guisilva301 e envie todos os arquivos desta pasta (incluindo os ícones e a pasta `backup-drive`).
2. **Settings → Pages → Branch `main` / root → Save**.
3. Endereço: https://guisilva301.github.io/nossa-casa/

### 3. Backup no Google Drive
1. Abra https://script.google.com com a mesma conta Google do Firebase → **Novo projeto** → nome `Backup Nossa Casa`.
2. Cole o conteúdo de `backup-drive/Codigo.gs` e troque `COLE_O_ID_DO_PROJETO` pelo ID do projeto do Firebase.
3. **Configurações do projeto → marcar "Mostrar arquivo de manifesto appsscript.json"** e cole o conteúdo de `backup-drive/appsscript.json`.
4. Escolha a função `instalar` e clique em **Executar** → autorize. Ela agenda o backup para todo dia às 23h e já grava o primeiro na pasta **Backups - Nossa Casa** do seu Drive.

### 4. Primeiro acesso
1. Entre no site com um dos logins → tela **Bem-vindos** → **Começar a usar**.
2. Em **Contas, cartões e categorias**: nomes e e-mails de vocês dois, bancos (com o saldo de hoje), cartões (dia de fechamento e vencimento).
3. Em **Contas fixas e salários**: aluguel, luz, água, internet, salários…
4. Em **Dinheiro guardado**: as caixinhas (reserva, viagem…) com o valor que já têm.

### 5. Instalar como aplicativo
- **Android (Chrome):** abrir o site → menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial").
- **iPhone (Safari):** abrir o site → botão compartilhar → **Adicionar à Tela de Início**.
- **PC:** é só abrir o endereço no navegador (no Chrome/Edge também dá para instalar pelo ícone na barra de endereço).

## Como o sistema calcula
- **Fluxo de caixa:** saldo no começo do mês + entradas − saídas, dia a dia. Contas fixas ainda não pagas aparecem como previsão. Compras no cartão não saem da conta na hora: entram pela fatura, no dia do vencimento.
- **Cartão:** compra no dia do fechamento ou depois vai para a fatura seguinte. Parcelado: cada parcela numa fatura. Contas fixas marcadas "no cartão" (Netflix, celular…) entram na fatura sozinhas.
- **Gastos do mês / orçamento:** pela data do gasto (cada parcela no mês dela), incluindo as contas fixas que ainda vão vencer. Pagar a fatura não conta como gasto de novo.
- **Dinheiro guardado:** guardar tira da conta escolhida e põe na caixinha; tirar faz o contrário. Rendimento: guardar sem escolher conta.
- **Ajustar saldo:** se a conta não bater com o banco, digite o saldo real e o sistema lança a diferença.
