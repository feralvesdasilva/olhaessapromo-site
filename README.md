# Olha Essa Promo — site público (MVP)

Site institucional estático da marca **Olha Essa Promo**
(`https://olhaessapromo.com.br`). Publicado via **GitHub Pages**, fora da VPS.

- HTML e CSS puros, sem JavaScript, sem analytics, sem cookies, sem formulários.
- Páginas: `index.html` (landing), `privacidade.html`, `termos.html`, `404.html`.
- Único asset: `assets/style.css` (wordmark tipográfico, sem imagem raster).
- Nenhum segredo, token ou credencial neste diretório/repositório.

## Estrutura

```
site/
├── index.html          # landing com os 3 nichos (Pet, Casa, Beleza)
├── privacidade.html    # política de privacidade (LGPD mínima)
├── termos.html         # termos de uso + disclosure de afiliado
├── 404.html            # página de erro
├── robots.txt
├── assets/style.css
└── README.md           # este arquivo
```

## Pré-visualizar localmente

```bash
# na raiz do repo do kit
python3 -m http.server 8000 --directory site
# abrir http://localhost:8000
```

## Publicação (GitHub Pages)

- Repositório público: **`feralvesdasilva/olhaessapromo-site`**
- Conteúdo: os arquivos deste diretório na **raiz** do branch `main`.
- Pages: **Deploy from a branch** → `main` / `/(root)`.
- Domínio customizado: **`olhaessapromo.com.br`** (apex canônico; `www` redireciona).
- URL padrão do Pages: <https://feralvesdasilva.github.io/olhaessapromo-site/>

### Fluxo de atualização

1. Editar os arquivos em `site/` no repositório do kit.
2. Copiar o conteúdo de `site/` para a raiz do repositório público e dar push no
   branch `main`.
3. O GitHub Pages reconstrói automaticamente em alguns minutos.

Se a API do GitHub Pages não estiver disponível, o fallback é manual (veja
abaixo) e não depende deste script.

## DNS no Registro.br

Configurar **exatamente** os registros abaixo (TTL 3600). O apex não aceita
CNAME; use os registros A/AAAA. Remova registros de estacionamento/redirecionamento
conflitantes antes.

| Tipo | Nome | Valor |
|---|---|---|
| A | `@` (olhaessapromo.com.br) | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `feralvesdasilva.github.io` |

Observações:
- Não crie CNAME no apex; não use `www` como A.
- A propagação pode levar de minutos a 24–48 h (Registro.br + cache).
- Depois que o DNS apontar para o GitHub, aguarde a emissão do certificado
  Let's Encrypt e ative **Enforce HTTPS** nas configurações do Pages.

## Verificação de domínio no Meta Business

1. No painel do Meta Business, solicite a verificação do domínio
   `olhaessapromo.com.br`.
2. Copie o token da meta tag `facebook-domain-verification`.
3. Substitua o placeholder em `site/index.html`:

   ```html
   <meta name="facebook-domain-verification" content="SUBSTITUIR_PELO_TOKEN_DO_META_BUSINESS">
   ```

   **Não** versionar tokens de verificação que sejam considerados segredo no seu
   fluxo; o valor da meta tag é público por natureza, mas confirme a orientação
   da Meta antes.
4. Republique o site e conclua a verificação no painel.
5. Use as URLs `https://olhaessapromo.com.br/privacidade.html` e
   `https://olhaessapromo.com.br/termos.html` nos cadastros do app Meta.

## Contato provisório (pendência antes do lançamento)

O contato oficial ainda não existe. O site marca explicitamente
**"Contato provisório: a definir"** no rodapé e nas páginas de privacidade e
termos. Antes de lançar as contas e divulgar o site:

1. Definir o e-mail oficial (ex.: `contato@olhaessapromo.com.br`).
2. Atualizar `index.html` (rodapé), `privacidade.html` e `termos.html`.
3. Republique.

## Fallback manual para Pages (se a API falhar)

1. No repositório público, abra **Settings → Pages**.
2. Em *Build and deployment*, escolha **Deploy from a branch** → `main` → `/(root)` → Save.
3. Em *Custom domain*, informe `olhaessapromo.com.br` e salve.
4. Configure o DNS conforme a tabela acima.
5. Quando o certificado estiver pronto, marque **Enforce HTTPS**.

## Checklist de publicação

- [x] Site estático criado (HTML/CSS, pt-BR, acessível, sem JS).
- [x] Repositório público criado e conteúdo publicado no branch `main`.
- [x] GitHub Pages habilitado (branch `main`, path `/`).
- [x] Custom domain configurado na API do Pages.
- [ ] DNS configurado no Registro.br (depende do acesso do titular).
- [ ] Certificado HTTPS emitido e **Enforce HTTPS** ativado (após DNS).
- [ ] Meta tag de verificação substituída e verificação concluída no Meta Business.
- [ ] Contato oficial definido e publicado (antes do lançamento).
