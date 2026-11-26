# 🎁 Amigo Secreto Rancho da Amizade

Sorteio de amigo secreto em uma única página, sem servidor e sem cadastro.
Cada participante recebe um link próprio, toca no presente e vê (e ouve) quem tirou.

## Publicar no GitHub Pages

1. Crie um repositório **público** no GitHub (ex: `F2FSecretSanta`).
2. Envie o arquivo `index.html` (pode arrastar pelo site do GitHub: *Add file → Upload files*).
3. Vá em **Settings → Pages** → *Source*: **Deploy from a branch** → branch `main`, pasta `/ (root)` → **Save**.
4. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/F2FSecretSanta/`.

## Fazer o sorteio

1. Abra o endereço publicado (não o arquivo no seu computador, senão os links não funcionam para os outros).
2. Coloque um nome por linha e clique em **Sortear**.
3. Um arquivo `backup-amigo-secreto-AAAA-MM-DD.json` é baixado. **Guarde em lugar seguro** (Drive, e-mail para você mesmo). Não abra: ele mostra quem tirou quem.
4. Mande para cada pessoa o link dela (botão **Copiar link** ou **WhatsApp**). Não abra os links você mesmo.

## Se der problema

Trocou de computador, limpou o navegador, perdeu a lista? Abra o site, clique em **Restaurar backup** e escolha o arquivo `.json`. Os mesmos links voltam, sem refazer o sorteio.

## Como funciona

- Ninguém tira a si mesmo e todo mundo é tirado exatamente uma vez.
- O resultado de cada pessoa vai embaralhado dentro do próprio link (depois do `#`), por isso não precisa de banco de dados.
- Ao revelar, o celular fala em voz alta: "Olá, Fulano! Seu amigo secreto é... Ciclano!", e o botão 🔊 repete. Precisa estar com o som ligado.
- É à prova de curioso comum, não de programador: dá para um entendido decifrar um link. Para um grupo de amigos, basta.

> ⚠️ Nunca suba o arquivo de backup `.json` para o repositório. O `.gitignore` já bloqueia isso.
