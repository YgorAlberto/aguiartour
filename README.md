# Aguiar Tour — Site Institucional

Site institucional da **Aguiar Tour Agência de Viagens**.

## Estrutura

```
AguiarTour/
├── index.html          # Página principal
├── css/styles.css      # Estilos
├── js/main.js          # Interatividade
├── assets/             # Logo e imagens da marca
├── CNAME               # Domínio personalizado
└── .nojekyll           # Configuração GitHub Pages
```

## Publicar no GitHub Pages

### 1. Criar repositório no GitHub

```bash
git init
git add .
git commit -m "Site institucional Aguiar Tour"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/aguiartour.git
git push -u origin main
```

### 2. Ativar GitHub Pages

1. Acesse o repositório no GitHub
2. Vá em **Settings → Pages**
3. Em **Source**, selecione **Deploy from a branch**
4. Branch: **main**, pasta: **/ (root)**
5. Clique em **Save**

O site ficará disponível em `https://SEU_USUARIO.github.io/aguiartour/`

### 3. Configurar domínio personalizado (aguiartour.com.br)

O arquivo `CNAME` já está configurado com `aguiartour.com.br`.

No GitHub:
1. **Settings → Pages → Custom domain**
2. Digite `aguiartour.com.br` e salve
3. Marque **Enforce HTTPS** quando disponível

No provedor do domínio (Registro.br ou similar), configure os registros DNS:

| Tipo  | Nome | Valor                        |
|-------|------|------------------------------|
| A     | @    | 185.199.108.153              |
| A     | @    | 185.199.109.153              |
| A     | @    | 185.199.110.153              |
| A     | @    | 185.199.111.153              |
| CNAME | www  | SEU_USUARIO.github.io        |

> A propagação DNS pode levar de algumas horas até 48h.

## Contato

- **WhatsApp:** (99) 98452-3834
- **E-mail:** contato@aguiartour.com.br
- **Instagram:** [@aguiartouragencia](https://www.instagram.com/aguiartouragencia/)
