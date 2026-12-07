# Lista de livros dos 15 anos

Site de uma página só (index.html). Cada pessoa escolhe um livro e ele fica indisponível para os outros.
As escolhas ficam guardadas em um banco gratuito do Google (Firebase). Faça a configuração abaixo uma vez só.

## Parte 1: criar o banco de dados (5 minutos)

1. Entre em https://console.firebase.google.com com sua conta Google e clique em **Criar um projeto**.
   Nome sugerido: `lista-15-anos`. Pode desativar o Google Analytics.
2. No menu da esquerda, abra **Build > Realtime Database** e clique em **Criar banco de dados**.
   Escolha uma região e comece no **modo bloqueado**.
3. Na aba **Regras**, apague tudo, cole o texto abaixo e clique em **Publicar**:

```json
{
  "rules": {
    "claims": {
      ".read": true,
      ".write": true,
      "$id": {
        ".validate": "newData.hasChildren(['n','name','status','at']) && newData.child('name').isString() && newData.child('name').val().length <= 30 && (newData.child('status').val() == 'reservado' || newData.child('status').val() == 'comprado')"
      }
    }
  }
}
```

4. Na aba **Dados**, copie o endereço que aparece no topo, parecido com
   `https://lista-15-anos-default-rtdb.firebaseio.com` (a região pode mudar o final).

## Parte 2: colocar o endereço no site

Abra o `index.html` em um editor de texto, procure a linha:

```js
var DB_URL = "COLE_AQUI_A_URL";
```

e troque `COLE_AQUI_A_URL` pelo endereço copiado, mantendo as aspas.

## Parte 3: publicar no GitHub Pages

1. Crie um repositório novo no GitHub (público) e envie `index.html` e este `LEIAME.md`.
2. Em **Settings > Pages**, em "Build and deployment", escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1 ou 2 minutos o site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`. Mande esse link para a família.

## Observações

- Quem tem o link consegue escolher livros, sem precisar de conta. Não compartilhe o link fora da família.
- A lista atualiza sozinha a cada 5 segundos.
- Cada pessoa só mexe nos livros que escolheu com o mesmo nome digitado. Se alguém digitar o nome de outra pessoa, consegue mexer no livro dela; isso é aceitável para uma lista de família.
- A aniversariante também vê a lista se abrir o link. Se for surpresa, não mande o link para ela.

## Atualizar um site que já está no ar

Para trocar a versão antiga por esta (com as capas dos livros): no repositório do GitHub, clique em **Add file > Upload files**
e envie o `index.html` novo **e a pasta `img`** (com as 15 fotos). Confirme em **Commit changes**.
O endereço do banco já vem preenchido na linha `var DB_URL`; se o seu terminar de outra forma, ajuste essa linha.
