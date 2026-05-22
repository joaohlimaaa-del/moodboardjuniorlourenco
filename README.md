# Moodboard — Deputado Federal Junior Lourenço

Site estático para apresentar a curadoria de looks da sessão de fotos do candidato, organizada por paleta de cores (branco, azul e preto) com sapatos selecionados e paleta da marca.

Inclui campos editáveis para anotação em cada look e botão para exportar todas as observações em `.txt`.

---

## Estrutura do projeto

```
moodboard-junior-lourenco/
├── index.html          # Página principal
├── css/
│   └── style.css       # Estilos
├── js/
│   └── script.js       # Anotações + exportação
├── assets/             # Imagens (logo + looks + sapatos)
├── .nojekyll           # Pula processamento Jekyll no GitHub Pages
├── .gitignore
└── README.md
```

---

## Imagens — colocar em `/assets/`

Salve cada imagem com EXATAMENTE estes nomes:

**Logo:**
- `logo.png`

**Looks brancos:**
- `look-branco-camisa.jpg`
- `look-branco-camiseta.jpg`
- `look-branco-polo.jpg`

**Looks azuis:**
- `look-azul-camisa.jpg`
- `look-azul-polo.jpg`
- `look-azul-camiseta.jpg`

**Looks pretos:**
- `look-preto-camisa.jpg`
- `look-preto-polo.jpg`
- `look-preto-camiseta.jpg`

**Sapatos:**
- `sapato-1.jpg`
- `sapato-2.jpg`
- `sapato-3.jpg`

---

## Como hospedar no GitHub Pages

### 1. Criar o repositório no GitHub

Acesse [github.com/new](https://github.com/new) e crie um repositório **público** (Pages gratuito exige repo público).

Sugestão de nome: `moodboard-junior-lourenco`

> Marque "Add a README file" como **desmarcado** — já tem um nesta pasta.

### 2. Subir o projeto

No terminal, dentro desta pasta:

```bash
cd ~/moodboard-junior-lourenco

git init
git add .
git commit -m "Moodboard inicial — sessão de fotos Junior Lourenço"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/moodboard-junior-lourenco.git
git push -u origin main
```

> Troque `SEU-USUARIO` pelo seu usuário do GitHub.

### 3. Ativar o GitHub Pages

1. Vá no repositório no GitHub
2. Clique em **Settings** (engrenagem no topo)
3. Menu lateral → **Pages**
4. Em **Source**, selecione **Deploy from a branch**
5. Em **Branch**, escolha `main` e pasta `/ (root)`
6. Clique em **Save**

Em 1-2 minutos o site fica online no endereço:

```
https://SEU-USUARIO.github.io/moodboard-junior-lourenco/
```

Esse é o link que você manda pro cliente.

---

## Como atualizar o site depois

Sempre que mudar fotos, textos ou anotações fixas:

```bash
git add .
git commit -m "Descrição da atualização"
git push
```

O GitHub Pages atualiza sozinho em ~1 minuto.

---

## Funcionalidades

- ✅ Layout responsivo (funciona em celular, tablet e desktop)
- ✅ Navegação fixa no topo com âncoras por cor
- ✅ Campos editáveis em cada look (anotações salvam no navegador)
- ✅ Exportação das anotações em arquivo `.txt`
- ✅ Versão pra impressão (Ctrl/Cmd + P gera PDF organizado)
- ✅ Placeholders automáticos enquanto as imagens não são adicionadas

---

## Observação sobre as anotações

As anotações são salvas no **localStorage do navegador** — ou seja, ficam **no dispositivo de quem acessa**. Não são compartilhadas entre pessoas.

Se o cliente fizer anotações no celular, elas ficam só no celular dele. Para coletar essas anotações, ele clica em **"📋 Exportar Anotações"** e te envia o `.txt` por WhatsApp/email.

---

**Agência Target** · 2026
