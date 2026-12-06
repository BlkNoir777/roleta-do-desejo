# Roleta do Desejo 2.0 — projeto compartilhado

Aplicativo web estático, em português, com sala compartilhada entre dois celulares usando Firebase Realtime Database e autenticação anônima.

## Publicação gratuita (GitHub Pages)

1. Crie uma conta no GitHub, se ainda não tiver.
2. Crie um repositório público chamado `roleta-do-desejo`.
3. Envie o arquivo `index.html` para a raiz do repositório.
4. Abra **Settings → Pages**.
5. Em **Build and deployment**, escolha **Deploy from a branch**, selecione `main` e `/ (root)`, depois salve.
6. O GitHub mostrará o endereço público do aplicativo.

## Configurar Firebase (plano Spark gratuito)

1. Acesse https://console.firebase.google.com/ e crie um projeto.
2. Adicione um aplicativo Web (ícone `</>`). Copie os valores de `firebaseConfig`.
3. Em **Authentication → Sign-in method**, habilite **Anonymous**.
4. Em **Realtime Database**, crie um banco de dados.
5. Copie a URL do banco de dados e preencha os cinco campos de configuração no aplicativo: API Key, Auth Domain, Database URL, Project ID e App ID.
6. Em **Realtime Database → Rules**, publique:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

Essas regras exigem autenticação, mas permitem que qualquer usuário autenticado no projeto leia/escreva no banco. O código aleatório da sala não substitui controle de acesso forte. Não use este protótipo para armazenar informações sensíveis, fotos ou conteúdo íntimo. Para um produto público, implemente regras por sala e validação no servidor.

## Como jogar

1. Cada pessoa abre o mesmo endereço publicado.
2. Digita seu apelido.
3. Uma pessoa toca em **Criar sala privada**.
4. Toca em **Compartilhar link** e envia o link pelo WhatsApp.
5. A outra pessoa abre o link, digita o apelido e toca em **Entrar na sala do link**.
6. Os dois veem a sala sincronizada.

## Observações do protótipo

- A roleta sorteia entre as missões ainda não usadas.
- Concluir ou passar encerra a missão atual.
- As cartas especiais ficam marcadas como utilizadas na sala.
- O botão de sair encerra a visualização naquele aparelho; não apaga a sala.
- A configuração Firebase fica salva no navegador usado para configurá-la.
- Para começar uma nova partida, crie uma nova sala.

Joguem apenas entre adultos, com consentimento mútuo. Passar ou parar deve ser sempre permitido.
