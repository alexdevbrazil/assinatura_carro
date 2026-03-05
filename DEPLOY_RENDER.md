# Publicar no Render.com

## O que está no repositório

- **index.html** – calculadora na raiz (Render serve na URL principal)
- **calculadora_carro.html** – mesmo conteúdo, mantido como referência
- **render.yaml** – configuração de Static Site para o Render
- **README.md** – descrição do projeto

## Configuração Git (repositório local)

Neste projeto está configurado:

- **user.name:** Alexdevbrazil  
- **user.email:** alex.alves.development@gmail.com  
- **remote origin:** `https://alexdevbrazil@github.com/alexdevbrazil/assinatura_carro.git`

O usuário na URL garante que o push use a conta **alexdevbrazil**. Se aparecer 403 (Permission denied to AlexVertek), remova a credencial antiga do GitHub no Windows:

1. **Win + R** → digite `control /name Microsoft.CredentialManager` → Enter  
2. **Credenciais do Windows** → **Credenciais genéricas**  
3. Procure **git:https://github.com** ou **github.com** → **Remover**  
4. Rode de novo: `git push origin main` e use a senha ou **Personal Access Token** da conta alexdevbrazil.

## 1. Enviar o código para o GitHub

```powershell
cd "c:\_trabalho\_Alex\_pessoal\AssinaturaCarro"
git add .
git commit -m "Sua mensagem"
git push origin main
```

## 2. Conectar o Render ao repositório

1. Acesse https://dashboard.render.com e faça login.  
2. **New +** → **Static Site**.  
3. Conecte o GitHub e escolha **alexdevbrazil/assinatura_carro**.  
4. O Render pode detectar o **render.yaml**; se pedir:
   - **Build Command:** (deixe vazio)
   - **Publish Directory:** `.`
5. Clique em **Create Static Site**.

O site ficará em uma URL como: `https://assinatura-carro.onrender.com`.

## 3. Deploys futuros

Cada `git push origin main` dispara um novo deploy automático no Render.
