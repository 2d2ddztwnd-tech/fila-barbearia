# Fila virtual - Ed Barber Studio

Tempo: uns 20 minutos, melhor fazer no computador. Tudo gratuito.

## 1. Criar o projeto no Firebase
Acesse https://console.firebase.google.com, entre com uma conta Google e clique em "Criar projeto". Pode desativar o Google Analytics.

## 2. Ligar o login
Menu Build > Authentication > Começar.
- Aba "Sign-in method": ative **Anônimo** e **E-mail/senha**.
- Aba "Users" > "Add user": cadastre o e-mail e a senha que o barbeiro vai usar.

## 3. Criar o banco de dados
Menu Build > Firestore Database > Criar banco de dados (modo produção, região southamerica-east1).
Aba "Regras": apague tudo, cole o conteúdo do arquivo `firestore.rules`, troque `SEU_EMAIL_AQUI` pelo e-mail do barbeiro (o mesmo do passo 2) e clique em Publicar.

## 4. Conectar o app
Engrenagem (Configurações do projeto) > "Seus apps" > ícone web `</>` > registre o app (nome qualquer, sem Hosting).
Copie os valores do `firebaseConfig` e cole no arquivo `public/config.js`.

## 5. Colocar no ar
Abra https://app.netlify.com/drop e arraste a pasta `public` inteira. Você recebe um link. Crie uma conta na Netlify para o site não expirar.

## 6. Usar
- Clientes: abram o link, escolham o serviço e entrem na fila. Sem conta.
- Barbeiro: no mesmo link, toque em "Área do barbeiro" (ou abra o link com `#barbeiro` no final) e entre com o e-mail e a senha do passo 2.
- Dica: gere um QR code do link e cole no balcão.

## Problemas
- "Não foi possível conectar": confira o `config.js`.
- Login do barbeiro não funciona: em Authentication > Settings > Authorized domains, adicione o domínio do link da Netlify.
- O botão "Chamar próximo" não faz nada: o e-mail nas regras não é o mesmo do login.
