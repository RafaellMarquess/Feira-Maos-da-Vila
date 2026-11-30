# Feira Mãos da Vila

Landing page desenvolvida como projeto acadêmico (empresa e informações fictícias) usando apenas HTML e CSS puro, sem dependências externas. 

O site reúne as informações principais do evento: data, horário, endereço, entrada, lista de expositores e programação. Também destaca a oficina de dobradura, que conta com 20 vagas preenchidas por ordem de chegada no local (sem inscrição prévia pelo site).

## Informações do Evento
- **Data:** 12/12/2026
- **Horário:** 10h às 18h
- **Local:** Praça das Araucárias, 100 - Vila Nova
- **Entrada:** Gratuita

## Tecnologias e Estrutura
- **HTML5** e **CSS3** (página única e responsiva)
- **SVGs embutidos** diretamente no código (evitando quebra de imagens)
- Hospedado via **GitHub Pages**

## Proposta de Domínio e Publicação
Para um cenário real de publicação, o domínio sugerido seria `www.maosdavila.com.br`. A configuração no GitHub Pages funcionaria da seguinte forma:

1. **Registro:** Aquisição do domínio no Registro.br.
2. **GitHub Pages:** Configuração do domínio em *Settings → Pages → Custom domain* (o que gera o arquivo `CNAME` na raiz do repositório).
3. **Apontamento DNS:** Criação de um registro `CNAME` no painel do registrador apontando `www` para `usuario.github.io`, além dos registros `A` para o domínio raiz (caso necessário).
4. **Segurança:** Ativação da opção *Enforce HTTPS* após a propagação do DNS.

*(Nota: Como se trata de um projeto fictício, o domínio não foi registrado e nenhum arquivo `CNAME` foi adicionado ao repositório).*

## Problemas resolvidos no desenvolvimento
- **[Coloque aqui o problema que vocês tiveram]:** [E como resolveram. Ex: *O CSS não carregava no GitHub Pages porque o arquivo principal estava como `Index.html` com letra maiúscula; renomeamos para `index.html` e o site normalizou.*]
