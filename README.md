# FORMA — AI Coach PWA

App de treino com IA para instalar no iPhone como PWA.

---

## 📦 Estrutura do projeto

```
forma-app/
├── index.html          ← entrada principal com meta tags iOS
├── package.json
├── vite.config.js
├── public/
│   ├── manifest.json   ← configuração PWA
│   └── icons/
│       ├── icon-192.png
│       └── icon-512.png
└── src/
    ├── main.jsx
    └── App.jsx         ← todo o app aqui
```

---

## 🚀 Deploy no Vercel (gratuito, ~5 minutos)

### 1. Criar conta e repositório

1. Crie conta em **github.com** (gratuito)
2. Crie conta em **vercel.com** com sua conta GitHub
3. Crie um repositório novo no GitHub chamado `forma-app`

### 2. Subir o código

```bash
# No terminal, dentro da pasta forma-app:
git init
git add .
git commit -m "primeiro deploy"
git remote add origin https://github.com/SEU_USUARIO/forma-app.git
git push -u origin main
```

### 3. Deploy no Vercel

1. Acesse **vercel.com/new**
2. Clique em "Import Git Repository"
3. Selecione o repositório `forma-app`
4. Clique em **Deploy** (as configurações já estão corretas)
5. Em ~1 minuto seu app estará em: `forma-app.vercel.app`

---

## 📱 Instalar no iPhone

1. Abra o link do seu app no **Safari** (obrigatório, não Chrome)
2. Toque no botão **Compartilhar** (ícone de caixa com seta ↑)
3. Role e toque em **"Adicionar à Tela de Início"**
4. Confirme o nome "FORMA" e toque em **Adicionar**
5. O ícone aparece na tela inicial como um app nativo ✅

---

## 🔑 Chave de API

Na primeira abertura, o app pede sua chave da API Anthropic:

1. Acesse **console.anthropic.com**
2. Vá em **API Keys** → **Create Key**
3. Cole a chave no app (começa com `sk-ant-`)

A chave fica salva apenas no seu iPhone (localStorage).  
Custo estimado: ~R$0,05 por conversa com o coach.

---

## ✏️ Personalizar

Para colocar sua chave direto no código (sem pedir na tela):

Em `src/App.jsx`, linha 1:
```js
const HARDCODED_API_KEY = "sk-ant-SUA_CHAVE_AQUI";
```

⚠️ Só faça isso se o repositório for **privado**.
