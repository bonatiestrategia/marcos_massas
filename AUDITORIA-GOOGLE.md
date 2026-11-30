# Varredura contra as políticas do Google

Auditoria de 30/11/2026, depois de entrarem o banner de cookies, a política de privacidade e a
página de contato. Tudo abaixo foi **medido**, não presumido: cada número veio de uma rodada no
Chromium servindo o site por HTTP, e os scripts estão em `.verificacao/scripts/`.

**Veredito: o site está apto a anunciar.** Nenhum item bloqueante em aberto. Há três melhorias
opcionais no fim, e uma recomendação que não é técnica.

---

## 1. Google Ads — políticas de destino

São as que reprovam anúncio. Todas passam.

| Exigência | Situação | Evidência |
|---|---|---|
| Anunciante identificável | **Passa** | Razão social, CNPJ, endereço completo e telefone no rodapé das 3 páginas e na `/contato/` |
| Política de privacidade acessível | **Passa** | `/privacidade/`, linkada no rodapé de todas as páginas |
| Divulgar a coleta de dados | **Passa** | Banner na primeira visita + seção de cookies na política |
| Destino funcional | **Passa** | 3 páginas respondem 200; 0 erros de console |
| HTTPS | **Passa** | Vercel serve só por HTTPS; raiz redireciona 308 para `www` |
| Conteúdo coerente com o anúncio | **Passa** | A página entrega o que a headline promete: catálogo real, sem preço inventado |
| Sem alegação enganosa | **Passa** | Nenhum preço, prazo, número de clientes ou selo sem origem. As 6 avaliações são do Google, transcritas na íntegra |
| Sem interstício que atrapalhe | **Passa** | O banner ocupa uma faixa no rodapé, não cobre o conteúdo nem exige clique para ler a página |

## 2. Google Search Essentials

| Exigência | Situação | Evidência |
|---|---|---|
| Rastreável | **Passa** | `robots.txt` responde 200 e libera tudo; `sitemap.xml` com as 3 URLs |
| Propriedade verificada | **Passa** | Search Console verificado em 24/11, método de arquivo |
| Canonical em cada página | **Passa** | As 3 apontam para o próprio endereço, com `www`, batendo com o domínio de produção |
| Um `<h1>` por página | **Passa** | Medido: 1 em cada |
| `lang` declarado | **Passa** | `pt-BR` nas 3 |
| Imagens com texto alternativo | **Passa** | Medido: **0** imagens sem `alt` |
| Título e descrição dentro do tamanho útil | **Passa** | Títulos de 39 a 69 caracteres; descrições de 153 a 170 |

### Dados estruturados

O `JSON-LD` da home declara um `FoodEstablishment`. O Google pune dado estruturado que afirma o que
a página não mostra, então **conferi uma a uma**: rua, bairro, CEP, cidade, telefone, horário,
região atendida e as três linhas de produto — **as dez afirmações aparecem no texto visível**.

## 3. Experiência de página

Medido em viewport de celular (390px), com as fontes e imagens vindo de arquivo:

| Página | Peso inicial | LCP | CLS |
|---|---:|---:|---:|
| `/` | 677 KB | 76 ms | **0** |
| `/privacidade/` | 241 KB | 48 ms | **0** |
| `/contato/` | 237 KB | 48 ms | **0** |

*LCP medido em servidor local, sem latência de rede — o número real será maior. O que ele mostra é
que não há bloqueio na estrutura da página.*

**A home pesava 1.570 KB** quando fontes e fotos estavam embutidas em base64 dentro do HTML. Agora
o HTML tem 72 KB e o resto vem de arquivos que o CDN da Vercel guarda em cache — quem volta ao site,
e quem abre uma segunda página, não baixa de novo.

**CLS zero nas três páginas, e isso deu trabalho.** Ao tirar as fontes do HTML, elas passaram a
chegar depois do primeiro desenho: o texto pintava na fonte do sistema e reflui ao trocar,
deslocando 0,0108. Resolvido pré-carregando as duas fontes da primeira dobra. O banner de cookies
entra com `transform` sobre posição fixa, então **não empurra conteúdo nenhum**.

## 4. Consent Mode v2 e LGPD

| Item | Situação |
|---|---|
| Consent Mode declarado antes do GTM | **Passa** — ordem conferida no `dataLayer`: `consent_default_definido` → `gtm.js` |
| Europa bloqueada por padrão | **Passa** — 32 países com os 4 sinais em `denied` |
| Recusar funciona de verdade | **Passa** — dispara `consent update` com `ad_storage`, `ad_user_data`, `ad_personalization` e `analytics_storage` em `denied` |
| Escolha persiste | **Passa** — gravada em `localStorage`, reaplicada ao recarregar |
| Dá para mudar de ideia | **Passa** — "Preferências de cookies" no rodapé reabre |
| Banner acessível por teclado | **Passa** — foco entra, circula dentro, `Esc` registra recusa |
| Política de privacidade com base legal e direitos do art. 18 | **Passa** |
| Canal de titular registrável | **Passa** — e-mail `marcossalgados058@gmail.com`, com WhatsApp como alternativa |

> **Postura adotada: opt-out**, por decisão do cliente. A medição começa junto com a página no
> Brasil e o banner oferece recusar. É o que a maioria dos sites brasileiros faz, mas é a posição
> mais frágil se a empresa for questionada — na prática os cookies já foram gravados quando a pessoa
> escolhe. A alternativa (bloquear até aceitar) está a uma troca de configuração de distância.

---

## Exceções aceitas, com a razão

**Links em prosa abaixo de 44px.** O verificador aponta links dentro de frases corridas — o
telefone e o e-mail no meio de um parágrafo, "página inicial", "Autoridade Nacional de Proteção de
Dados". Alargá-los para 44px quebraria a entrelinha do texto. A WCAG 2.5.8 isenta explicitamente
link embutido em sentença, e todos os **links de ação** (botões, telefone e e-mail no rodapé,
"Voltar ao site", faixa legal) estão em 44px. A home está com **zero avisos**.

**`overused-font: fraunces`.** Vem da revisão anterior e segue valendo pelo mesmo motivo: trocar a
tipografia é redesenho, não ajuste. Documentado no `REVISAO-IMPECCABLE.md`.

---

## Oportunidades, em ordem de retorno

1. **Trocar o link do Facebook pelo endereço canônico.** O que está publicado é um link de
   *compartilhamento* (`facebook.com/share/1AHcVCikuM/`), que funciona por redirecionamento. O
   endereço próprio da página (`facebook.com/NomeDaPágina`) é mais estável, aparece legível para
   quem passa o mouse, e é o que o `sameAs` do `JSON-LD` deveria declarar para o Google ligar o
   site ao perfil com segurança. ~2 minutos, assim que o endereço estiver em mãos.
2. **Dados estruturados na `/contato/`.** A página tem endereço, telefone e horário em texto, mas
   nenhum `JSON-LD`. Repetir ali o `FoodEstablishment` ajuda a busca local. ~15 minutos.
3. ~~**O logo pesa 50 KB.**~~ **Feito em 30/11/2026: 49,5 KB → 16,5 KB**, WebP *near-lossless*,
   67% menor, em todas as páginas.

   *Minha estimativa anterior de "uns 8 KB" estava errada* — só se chegaria lá degradando o logo.
   Testei: PNG de paleta com 128 cores dá 12 KB, mas a 4× de ampliação o contorno branco do oval
   vira linha pontilhada e o degradê enche de ruído. Inaceitável numa marca. O *near-lossless*
   concentra o desvio nas bordas anti-serrilhadas — invisível a 4×, confirmado por mapa de
   diferença. O PNG original fica no repositório como fonte, sem ser servido.
4. **Google Business Profile.** Não é item de site, mas para uma fábrica que vende para a vizinhança
   comercial rende mais que qualquer ajuste desta lista. O endereço e o horário já estão coerentes
   entre site e dados estruturados, que é o que o Google cruza.

---

## O que esta auditoria não é

Não é parecer jurídico. A política de privacidade foi escrita a partir do que o site de fato faz, e
as bases legais do art. 7º foram escolhidas com cuidado — mas essa escolha é decisão de risco, não
de redação, e merece a leitura de um advogado antes de a empresa depender dela.

Também não substitui o teste no ar: estes números saíram de servidor local. Depois do deploy, vale
rodar o PageSpeed Insights na URL real e conferir o modo de visualização do GTM.
