# Feira Mãos da Vila

Projeto acadêmico - empresa e informações fictícias.

Página única (HTML + CSS, sem dependências externas) com data, horário, local, entrada, expositores e programação da feira. A oficina de dobradura tem 20 vagas por ordem de chegada no local, sem inscrição pelo site.

## Como publicar no GitHub Pages

1. Crie um repositório público (ex.: `feira-maos-da-vila`) e envie `index.html` e este `README.md` para a branch `main`.
2. No repositório: **Settings → Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e clique em **Save**.
4. Aguarde 1 a 2 minutos. O endereço público será `https://SEU-USUARIO.github.io/feira-maos-da-vila/`.
5. Quando o HTTPS estiver disponível, confira se **Enforce HTTPS** está marcado.

## Checklist de testes

- [ ] Site abre pelo endereço público (`https://...github.io/...`)
- [ ] Cadeado de HTTPS aparece, sem aviso de conteúdo misto
- [ ] Todos os links do menu levam à seção correta
- [ ] Não há imagens quebradas (os desenhos são SVG embutido no HTML)
- [ ] Visualização no celular: sem rolagem lateral, textos legíveis, menu quebra em linhas
- [ ] Rodapé mostra: "Projeto acadêmico - empresa e informações fictícias."
- [ ] Informações conferem: 12/12/2026, 10h às 18h, Praça das Araucárias, 100 - Vila Nova, entrada gratuita
- [ ] Aviso das 20 vagas por ordem de chegada, sem inscrição pelo site

## Proposta de domínio (apenas proposta, não será configurada)

**Domínio sugerido:** `www.maosdavila.com.br`

> Importante: o domínio é fictício e **não deve ser salvo** em *Settings → Pages → Custom domain*, nem deve existir um arquivo `CNAME` no repositório. O texto abaixo explica como seria feito.

### Como configuraríamos, passo a passo

1. **Registrar o domínio** em um registrador (ex.: Registro.br para `.com.br`).
2. **No GitHub:** *Settings → Pages → Custom domain* → digitar `www.maosdavila.com.br` → **Save**. O GitHub cria automaticamente um arquivo chamado `CNAME` na raiz do repositório com esse domínio dentro.
3. **No painel de DNS do registrador**, criar um registro **CNAME**:

   | Tipo  | Nome (host) | Valor (aponta para)     |
   |-------|-------------|-------------------------|
   | CNAME | `www`       | `SEU-USUARIO.github.io` |

   O valor é o endereço padrão do GitHub Pages do usuário ou organização, **sem** o nome do repositório.
4. **(Opcional) Domínio raiz** `maosdavila.com.br` (sem o `www`): criar registros **A** apontando para os IPs do GitHub Pages (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`). Confirmar os valores atuais na documentação oficial do GitHub Pages antes de usar. O GitHub redireciona entre o raiz e o `www`.
5. **Aguardar a propagação do DNS** (de minutos a 24h). Em *Settings → Pages* o GitHub mostra "DNS check successful" quando estiver correto.
6. **Marcar "Enforce HTTPS"**. O GitHub emite o certificado automaticamente após a verificação do DNS.

### O que é cada coisa

- **Custom domain:** campo do GitHub Pages que diz "este site responde neste endereço".
- **CNAME (registro DNS):** um apelido; diz à internet que `www.maosdavila.com.br` é o mesmo que `SEU-USUARIO.github.io`.
- **Arquivo `CNAME` no repositório:** guarda o domínio personalizado para que ele não se perca a cada publicação.

### Erros comuns

- Colocar o nome do repositório no valor do CNAME (o certo é só `usuario.github.io`).
- Esquecer de remover o `CNAME` de testes antigos, o que deixa o site fora do ar.
- Tentar marcar HTTPS antes de o DNS propagar.

## Problema encontrado e como foi resolvido (modelo para a apresentação)

Use um problema **real** que a equipe teve. Exemplos do que costuma acontecer:

- Site abriu sem estilo/em branco: o arquivo estava com nome `Index.html` (maiúscula) e o GitHub Pages diferencia maiúsculas de minúsculas → renomeado para `index.html`.
- Página 404 logo após publicar: o Pages estava apontando para a branch/pasta errada → ajustado em *Settings → Pages*.
- Layout estourando no celular: faltava a tag `viewport` → incluída no `<head>`.
