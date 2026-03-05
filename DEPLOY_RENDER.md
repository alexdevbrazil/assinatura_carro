# Publicar no Render.com

## O que já está pronto

- **index.html** – cópia da calculadora na raiz (Render abre na URL principal)
- **calculadora_carro.html** – arquivo original mantido
- **render.yaml** – configuração de Static Site para o Render
- **Git** – repositório inicializado, commit feito, remote `origin` = `https://github.com/alexdevbrazil/assinatura_carro.git`

## 1. Enviar o código para o GitHub

O push falhou porque o Git está usando a conta **AlexVertek**, que não tem permissão em **alexdevbrazil/assinatura_carro**. Escolha uma opção:

### Opção A – Você é o dono do usuário alexdevbrazil

1. Crie o repositório no GitHub (se ainda não existir):  
   https://github.com/new → nome: `assinatura_carro`, dono: **alexdevbrazil**
2. No terminal, faça login no Git com a conta **alexdevbrazil** (ou use SSH/Token dessa conta) e rode:

```powershell
cd "c:\_trabalho\_Alex\_pessoal\AssinaturaCarro"
git push -u origin main
```

### Opção B – Repositório é de outra pessoa (alexdevbrazil)

- Peça a essa pessoa para te adicionar como **collaborator** em  
  https://github.com/alexdevbrazil/assinatura_carro/settings/access  
- Depois que você tiver acesso, rode no projeto:

```powershell
cd "c:\_trabalho\_Alex\_pessoal\AssinaturaCarro"
git push -u origin main
```

### Opção C – Usar seu próprio repositório (AlexVertek)

Se quiser publicar no **seu** GitHub:

```powershell
cd "c:\_trabalho\_Alex\_pessoal\AssinaturaCarro"
git remote remove origin
git remote add origin https://github.com/AlexVertek/assinatura_carro.git
# Crie o repositório "assinatura_carro" em github.com/AlexVertek antes
git push -u origin main
```

Depois, no Render, conecte esse repositório (AlexVertek/assinatura_carro).

## 2. Conectar o Render ao repositório

1. Acesse https://dashboard.render.com e faça login.
2. **New +** → **Static Site**.
3. Conecte o GitHub e escolha o repositório **alexdevbrazil/assinatura_carro** (ou o que você usou no passo 1).
4. O Render pode detectar o **render.yaml** e usar:
   - **Build Command:** (vazio)
   - **Publish Directory:** `.` (raiz)
5. Clique em **Create Static Site**.

O site ficará em uma URL como:  
`https://assinatura-carro.onrender.com` (ou o nome que você definiu).

## 3. Próximos deploys

Sempre que fizer alterações:

```powershell
cd "c:\_trabalho\_Alex\_pessoal\AssinaturaCarro"
git add .
git commit -m "Sua mensagem"
git push
```

O Render faz o deploy automático a cada push na branch configurada (em geral `main`).
