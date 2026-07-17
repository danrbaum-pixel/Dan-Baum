# Contábil Varejo — Sistema de Controle

Aplicação web de **arquivo único** (`Controle_Organograma.html`), sem build e sem servidor. Os **dados** ficam no **Firebase** (não no arquivo), então publicar ou atualizar o site **não afeta os dados** — todos que abrem a URL veem a mesma base ao vivo.

Documentação técnica: [DOCUMENTACAO.md](DOCUMENTACAO.md).

---

## Publicar com GitHub + Vercel

A cada `git push`, o Vercel republica o site sozinho.

### 1. Enviar o projeto para o GitHub

No terminal, dentro desta pasta:

```bash
git init
git add .
git commit -m "Sistema Contábil Varejo"
```

Crie um repositório no GitHub (recomendado: **privado**) e conecte:

```bash
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```

> O `.gitignore` já impede que os arquivos de **backup** (que têm senhas em texto puro) subam para o GitHub.

### 2. Publicar no Vercel

1. Acesse [vercel.com](https://vercel.com) e entre com a conta do GitHub.
2. **Add New… → Project** e importe o repositório.
3. Não há configuração de build (é site estático). Clique em **Deploy**.
4. O Vercel gera uma URL, algo como `https://seu-app.vercel.app`. O `vercel.json` faz a raiz (`/`) abrir o sistema direto.

### 3. Autorizar o domínio no Firebase (OBRIGATÓRIO)

Sem este passo, **o login falha** no site publicado.

- Firebase Console → **Authentication** → **Settings** → **Authorized domains** → **Add domain**
- Adicione o domínio do Vercel (ex.: `seu-app.vercel.app`) e, se usar domínio próprio depois, adicione-o também.

### 4. Conferir a segurança do banco (OBRIGATÓRIO)

Como o site fica acessível na internet, o que protege os dados é o login **mais** as regras do banco.

- Firebase Console → **Realtime Database** → **Rules**
- Confirme que leitura e escrita exigem autenticação (algo como `".read": "auth != null"`, `".write": "auth != null"`), **não** `true`.

> ⚠️ A aba **Senhas** guarda senhas de clientes em texto puro. Quem conseguir logar vê tudo. Avalie se essa aba deve ficar num sistema exposto na internet.

---

## Atualizar o site depois

1. Edite o `Controle_Organograma.html` (e registre a mudança em `DOCUMENTACAO.md`).
2. No terminal:

```bash
git add .
git commit -m "Descreva a mudança"
git push
```

3. O Vercel detecta o push e republica em segundos. **Os dados no Firebase permanecem intactos.**

---

## Antes de confiar na versão publicada

Se você vinha usando o sistema abrindo o arquivo local **sem fazer login**, seus dados podem estar apenas no `localStorage` deste computador — e **não no Firebase**. Nesse caso, na versão publicada você veria o Firebase (possivelmente vazio ou desatualizado).

Garanta que fez login e que os dados subiram, ou **restaure seu backup uma vez** na versão hospedada (botão de restaurar backup dentro do sistema).

---

## O que nunca versionar

- **Arquivos de backup** (`ContabilVarejo_backup_*.json`) — contêm todos os dados e as senhas em texto puro. Já estão no `.gitignore`.
