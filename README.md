# Kasia Idiomas — página de vendas

- URL pública: https://kasia-idiomas.vercel.app
- Projeto Vercel: `kasia-idiomas` (conta do Elbio), Vercel-only, sem Supabase.
- Ficheiros: `index.html` (página completa) + `portrait.jpg` (foto real extraída do CV atualizado).
- WhatsApp de agendamento: +48 694 015 625 (número do CV) via wa.me/48694015625, mensagem pré-preenchida pelo formulário.
- Aula teste: GRÁTIS (confirmado pelo Elbio em 2026-12-13).
- Sem preços na página — "consulte valores pelo WhatsApp". Sem depoimentos/resultados inventados.
- Factos só do CV: polaco nativo, espanhol C2, português C2, inglês C1, italiano B2; mestrado Linguística Aplicada (Varsóvia), Erasmus Madrid; intérprete/professora no Reino Unido 2018-2020; contabilista sénior; recrutadora LATAM→Polónia desde 2024.

## A confirmar com Elbio/Kasia
- Preços/pacotes das aulas (para pôr na página se quiserem).
- Se o WhatsApp +48 694 015 625 é o número certo para vendas.
- Horários/disponibilidade e duração da aula teste grátis.
- Domínio próprio (ex.: subdomínio) para esconder o vercel.app, se quiserem.

## Republicar
Deploy inline via conector Vercel (`create_deployment`, target production, name kasia-idiomas, files index.html utf-8 + portrait.jpg base64).

## Redesign 2026-12-13 (pedido do Elbio: "muito estranho", emojis infantis)
- Visual editorial premium: azul-marinho + branco quente + dourado discreto; tipografia Newsreader (títulos) + Inter (texto).
- ZERO emojis/bandeiras/ícones coloridos em toda a página (verificado por script no HTML ao vivo).
- Dores em lista numerada 01–08 com linhas finas; idiomas em linhas editoriais com selo de nível; faixa de credenciais azul-marinho; passos numerados; formulário ao lado do texto; foto recortada 4:5 em moldura com legenda (sem badge sobre a foto).
- Republicado e verificado: https://kasia-idiomas.vercel.app 200, foto 200, wa.me/48694015625 presente.

## Mapa-múndi 2026-12-13 (pedido do Elbio: países/mapa, profissionalismo)
- Nova secção "Alcance internacional" azul-marinho após a faixa de credenciais: mapa-múndi pontilhado elegante gerado por SVG/JS próprio (sem imagem externa), marcadores dourados com arcos tracejados a partir de Varsóvia para Madrid, Londres, Lisboa, São Paulo e América Latina, legendas profissionais (ocultas no mobile, onde fica a lista de países).
- Lista de países ligada ao mapa só com factos reais do CV: Polônia/Varsóvia, Espanha/Madrid, Reino Unido 2018-2020, Portugal/Brasil português C2, mercados LATAM, aulas online.
- Link "Alcance internacional" no menu. Zero emojis mantido (verificado no HTML ao vivo).
- Republicado e verificado: https://kasia-idiomas.vercel.app 200, foto 200, wa.me/48694015625 presente.

## Upgrade conversão 2026-12-13 (padrões Preply/italki/professores particulares)
- Hero reforçado com prova rápida (aula grátis, plano individual, explicação em português/espanhol); CTA fixo mobile e header mantidos.
- Nova secção Pacotes: 4 / 8 (recomendado) / 12 aulas por mês, SEM preços inventados — "valor confirmado na aula teste grátis"; agenda limitada sem números falsos de escassez.
- Teste de nível interativo: 5 perguntas de autoavaliação, resultado estimado A0 a B2+ com CTA WhatsApp já com idioma+nível na mensagem. JS validado (node --check).
- Secção Plano e progresso: plano individual, prática desde a 1ª aula, revisão de progresso.
- FAQ com objeções: não gostar da aula teste, fidelidade, falta de tempo, desistência de aplicativos.
- Mapa-múndi, zero emojis, visual navy/branco/dourado mantidos. Republicado e verificado 200, foto 200, zero emojis no HTML ao vivo.
- Ainda a confirmar: preços reais dos pacotes, duração das aulas/teste, horários, WhatsApp de vendas, domínio próprio.

## Checkout demo 2026-12-13 (pagamento fictício/em ativação)
- Botões dos pacotes 4/8/12 abrem modal de checkout premium (navy/branco/dourado, zero emojis): escolha de pacote, nome/e-mail/idioma, métodos Cartão, MB WAY, Multibanco, BLIK, Bizum e Pix (opções selecionáveis com país), resumo ao vivo, botão "Continuar para pagamento".
- HONESTIDADE: nenhum dado de cartão é pedido/recolhido e nenhum pagamento falso é simulado como real. Rótulo visível "Pagamento online em ativação" no cabeçalho do modal, sob o botão e na mensagem final.
- Ao continuar: mensagem clara de ativação + botão WhatsApp wa.me/48694015625 com mensagem pré-preenchida (nome, pacote, idioma, método, e-mail) para confirmar valor/horários e agendar aula teste grátis. Valor continua "confirmado na aula teste grátis", sem preços inventados.
- PARA LIGAR PAGAMENTO REAL: no fim do index.html, objeto JS `PAYMENT_LINKS` — colar o link Stripe/Mollie de cada pacote ('4 aulas por mês', '8 aulas por mês', '12 aulas por mês'); com link preenchido, "Continuar para pagamento" abre esse link em vez da mensagem de ativação. Depois atualizar/remover os rótulos "em ativação" e pôr preços reais.
- Republicado e verificado: https://kasia-idiomas.vercel.app 200, foto 200, zero emojis, JS validado (node --check).

## Multilingue 2026-12-13 (auto-deteção por país/idioma do browser)
- 5 idiomas completos: PT (default), ES, EN, PL, IT. Abre em italiano em Itália, espanhol em Espanha, português no Brasil/Portugal, etc., via `navigator.languages`.
- Seletor profissional no header PT | ES | EN | PL | IT (sem bandeiras/emojis), escolha guardada em localStorage (`kasia-lang`), `?lang=es|en|pl|it|pt` sobrepõe.
- Traduzido tudo: hero, dores, mapa (legendas), idiomas, sobre, passos, pacotes, quiz (perguntas, resultado e mensagem WhatsApp), checkout demo (incl. rótulo "pagamento online em ativação"), FAQ, formulário, placeholders, título/meta.
- Implementação: `index.html` (PT + loader) + `lang-es.json`/`lang-en.json`/`lang-pl.json`/`lang-it.json` carregados só no idioma necessário (dicionário PT→tradução + meta + textos dinâmicos). Fontes de tradução: `i18n-es.json` etc. (294 textos + attrs/mapa/meta).
- Deploy: ficheiros lang-*.json e portrait.jpg via `upload_file` (SHA1) + `create_deployment` com index.html inline e referências SHA (limite de tamanho de argumentos). Deployment dpl_BdyiWpLRejeUYgak1XB7vakJS5Wn READY.
- Verificado ao vivo: /, ?lang=es/it/pl/en/pt, lang-*.json e portrait.jpg todos 200; JS validado (node --check); zero emojis.

## Globo + página curta 2026-12-13 (pedidos do Elbio)
- Mapa plano substituído por globo terrestre pontilhado em canvas próprio (sem libs): rotação lenta, arrastar para girar, marcadores/arcos dourados SEM rótulos de cidades, lista de países ao lado (desktop) / abaixo (mobile), pausa fora do ecrã, `prefers-reduced-motion` respeitado.
- Página muito mais objetiva: removidos faixa de credenciais, secção Plano e progresso, prova do hero e repetições; dores 8→4, FAQ 10→5, espaçamentos/títulos mais apertados em todas as secções. Mantidos hero+aula grátis, globo, idiomas, pacotes+checkout demo, teste de nível, formulário WhatsApp, FAQ curta.
- Título da secção e dica "Arraste para girar" traduzidos nos 5 idiomas (lang-*.json).
- Deployment dpl_CYaTf3rsojudfP3wazXSu9Xm398y READY; verificado ao vivo: /, ?lang=es/en/pl/it, lang-*.json e portrait.jpg todos 200; JS node --check; zero emojis.

## Essencial + globo no hero + marcadores clicáveis 2026-12-13 (final)
- Globo pontilhado movido para o FUNDO do hero (hero azul-marinho, canvas em segundo plano atrás de título+foto, opacidade reduzida no mobile, pausa fora do ecrã e com o ponteiro sobre o hero, `prefers-reduced-motion` respeitado). Secção separada do globo/mapa e lista longa de países REMOVIDAS; fica uma linha curta de credibilidade no hero (Polônia/Espanha/Reino Unido/Portugal/Brasil/América Latina, factos do CV) + chips de credenciais.
- Marcadores dourados proeminentes e CLICÁVEIS no globo = idioma a estudar: Polaco (Varsóvia), Espanhol (Madrid), Português (Lisboa e São Paulo), Inglês (Londres), Italiano (Roma). Chips acessíveis "Quero aprender:" no hero fazem o mesmo (mobile/teclado). Selecionar pré-preenche formulário de agendamento + teste de nível + checkout (por índice, funciona em qualquer idioma da interface), destaca chip e marcador, mostra confirmação traduzida (toast) e faz scroll para a aula teste grátis.
- Cortes "só o essencial": dores 4 só com títulos (sem parágrafos nem subtítulo), linha "Preparação para entrevista" removida dos idiomas (ficam os 5 idiomas com níveis), intro do Sobre removida (fica lista de credenciais), bullets dos pacotes aparados, objetivos do formulário 13→6, campo de mensagem livre removido, CTA fixo mobile simplificado para "Agendar aula teste grátis", link "Alcance internacional" fora do menu. Mantidos: hero+aula grátis+chips, idiomas/níveis, sobre conciso, como funciona (3 passos), pacotes 4/8/12+checkout demo honesto, teste de nível, formulário WhatsApp, FAQ 5, CTA final, seletor PT/ES/EN/PL/IT com auto-deteção.
- Textos novos traduzidos nos 4 lang-*.json (chips de nível, linha de países, "Quero aprender:", confirmação de idioma selecionado). Strings removidas ficam nos dicionários, inofensivas; i18n-*.json posicionais não foram tocados (não são usados em runtime).
- Deployment dpl_3wDqvXGhZcMoHir1aV8M3AmaAQw4 READY (production). Verificado ao vivo: /, ?lang=es/en/pl/it, lang-*.json e portrait.jpg todos 200; canvas do globo dentro do hero; JS node --check; zero emojis; wa.me/48694015625 e rótulo "Pagamento online em ativação" presentes.

## Foto dentro do globo 2026-12-13
- Retrato do hero transformado em círculo dentro do globo de fundo: moldura circular com anel dourado, halo/orbitas tracejadas, legenda centrada por baixo; `pointer-events:none` na figura para os marcadores clicáveis do globo continuarem a funcionar através dela. Mobile max-width 300px.
- Deployment dpl_8Dy52LxtrHJkgZnN6hy5nd8kzbjW READY; verificado 200 em /, ?lang=it, portrait.jpg, lang-es.json.

## Globo apresentado / foto sem moldura 2026-12-13
- Retrato real é só rosto/ombros, sem mãos visíveis: NÃO foi gerada mão/corpo IA. Moldura/anel/órbitas removidos; foto funde-se no hero azul-marinho com máscara radial suave (sem bordas artificiais).
- Globo pontilhado a girar passou a orbe em primeiro plano no canto inferior da foto, como se ela o apresentasse; marcadores dourados clicáveis continuam a selecionar o idioma a estudar (chips acessíveis mantidos).
- Deployment dpl_Ge5dPt3QX4tufAGHgrPLTfiXW6Fr READY; verificado 200 em /, ?lang=it, portrait.jpg, lang-es.json; JS node --check; zero emojis.

## Foto pôr do sol a olhar para o globo 2026-12-13
- Elbio enviou 3 fotos do Instagram @kasijka ("Kate WA"): pôr do sol de casaco jeans a olhar de lado (BASE usada), vestido verde com bebida e retrato de top preto (só referência de rosto, não usadas na página).
- `hero-sunset.jpg`: foto real do pôr do sol, barra preta inferior cortada, upscale suave 323→880px + cor/contraste/nitidez ligeiros. Sem rosto/corpo/mão gerados por IA. Honesto: fonte de baixa resolução, fica suave no hero (a máscara radial de fusão com o azul-marinho ajuda).
- Globo orbe movido para a DIREITA, na direção do olhar dela (right:-24px, 312px; mobile 238px), marcadores dourados clicáveis = idioma a estudar mantidos. Foto sem moldura, fundida no hero.
- Deployment dpl_5Yz5RftDPDniDhUsehtU6qJAfTz3 READY; verificado 200 em /, ?lang=es/en/pl/it, hero-sunset.jpg, portrait.jpg, lang-es.json; JS node --check; zero emojis.

## Foto HD + globo canto superior direito 2026-12-13
- Elbio achou a foto do pôr do sol feia/baixa qualidade e enviou foto HD (cabelo castanho longo, top preto, parede creme, cabeça inclinada a olhar para a câmara).
- `hero-kasia.jpg`: 599×752 nativo, JPEG progressivo q88 otimizado (83 KB, de PNG 521 KB), nitidez ligeira apenas — sem alterações IA a rosto/corpo/roupa. Substitui hero-sunset.jpg no hero e no og:image.
- Globo a girar movido para o canto SUPERIOR DIREITO (top:-18px, right:-16px, 236px; mobile 176px), no espaço livre da parede, sem tapar o rosto. Foto sem moldura, máscara radial suave fundida no azul-marinho, proporção 599/752.
- Marcadores dourados clicáveis + chips "Quero aprender:" mantidos; zero emojis; 5 idiomas.
- Deployment dpl_1a78GPkv2Hr5gSU21UrmVv8V76wJ READY; verificado 200 em /, ?lang=es/en/pl/it, hero-kasia.jpg, portrait.jpg, lang-*.json; JS node --check; zero emojis.

## Foto menor + globo maior 2026-12-13
- Pedido do Elbio: foto um pouco menor, globo bem mais visual no canto superior direito, quase a tocar o rosto/cabelo mas sem tapar o rosto.
- Desktop: figura 440px, foto 74% (~326px, antes ~394px) deslocada para baixo/esquerda (margin-top 56px); globo 236→330px (top:-24px, right:-14px), borda do círculo junto ao cabelo/rosto sem o cobrir.
- Mobile: figura max 360px, foto 76% (margin-top 48px); globo 176→262px (top:-20px, right:-18px).
- Marcadores dourados clicáveis + chips mantidos (hit-test escala com o canvas); zero emojis; 5 idiomas.
- Deployment dpl_DaciFiR8LUTEkBM6xWMSPHBixnLq READY; verificado 200 em /, ?lang=es/en/pl/it, hero-kasia.jpg, portrait.jpg, lang-*.json; JS node --check; zero emojis.

## Globo ainda maior + mais vivo 2026-12-13
- Pedido do Elbio: globo um pouco maior ainda, tocando mesmo no cabelo dela sem entrar no rosto; e mais vivo/brilhante (estava meio apagado).
- Desktop: globo 330→388px (top:-84px, right:-80px), foto 74%→70% com margin-top 78px — borda do globo encostada ao cabelo, rosto livre. Mobile: globo 262→312px (top:-68px, right:-64px), foto 72% margin-top 66px.
- Vivacidade: filtro CSS brightness(1.18) saturate(1.25) + halo dourado mais forte; disco do globo mais opaco/azul, pontos dos continentes mais claros e maiores (quase opacos), grelha mais visível, arcos dourados mais brilhantes, marcadores dourados com glow (shadowBlur) e anel exterior mais forte. Profissional, sem néon.
- Marcadores clicáveis + chips mantidos; zero emojis; 5 idiomas.
- Deployment dpl_3wGhFB66Uc6WBScYDY2h9AsfApqm READY; verificado ao vivo 200 em /, ?lang=es/en/pl/it, hero-kasia.jpg, portrait.jpg, lang-*.json; CSS novo confirmado no HTML servido; JS node --check; zero emojis.

## Recorte transparente + globo atrás dela 2026-12-13
- Fundo da foto HD removido com rembg (isnet-general-use, alpha matting): `hero-kasia-cutout.webp` transparente 580×589, 85 KB (PNG também guardado localmente). Bordas do cabelo limpas verificadas visualmente sobre azul-marinho; sem alterações ao rosto/roupa.
- Globo maior e atrás dela: 470px desktop / 380px mobile, z-index abaixo do recorte, centrado atrás da cabeça/cabelo, parcialmente tapado por ela, rosto livre. Recorte 86% da figura, sem máscara radial, sombra suave.
- Marcadores clicáveis mantidos: clique é tratado no hero inteiro e a figura tem pointer-events:none, por isso marcadores funcionam mesmo sobre o recorte; chips "Quero aprender:" intactos.
- Deployment dpl_2nTa4a2nyBktqekT1xyfNrD5VHSS READY; verificado 200 /, ?lang=es/en/pl/it, hero-kasia-cutout.webp, portrait.jpg, lang-*.json; JS node --check; zero emojis.

## Foto blazer creme + base alinhada 2026-12-13
- Elbio enviou PNG transparente novo (blazer creme, cabelo longo) e pediu trocar a foto anterior (inclinada/cortada), globo animado atrás dela, proporções preservadas, base do retrato alinhada à parte inferior do hero, ajuste mobile.
- `hero-kasia-blazer.webp` 680×919 (recorte limpo de artefactos de borda, sem alterações ao rosto/roupa); globo 524px desktop / 432px mobile atrás da cabeça/ombros, marcadores clicáveis mantidos.
- Hero sem padding inferior; figura `align-self:end`, foto encostada à base da secção, legenda em cartão translúcido sobre a base. Mobile idem (foto 84%).
- Deployment dpl_EAo1GNjTo11pxMNDXPkSKpiUYS2Y READY; verificado 200 em /, ?lang=es e hero-kasia-blazer.webp; foto antiga já não referenciada.

## Ajustes título/menu/âncoras/responsivo 2026-12-13
- Causa do "idiomapara"/"languageto": o loader i18n substituía cada text node pela versão trimmed, apagando espaços à volta do <em> dourado. Corrigido preservando espaço inicial/final de cada nó — vale para os 5 idiomas e qualquer destaque inline (verificado por simulação PT/ES/EN/PL/IT).
- Menu: 48px entre logotipo e primeiro item; navegação completa a partir de 1024px (tablet sem aperto), header compacto ≤560px e CTA do header oculto ≤460px (fica a barra fixa inferior com o mesmo CTA).
- Âncoras: `scroll-padding-top:88px` + `scroll-margin-top:88px` nas secções — cabeçalho sticky (64px) já não esconde títulos.
- Responsivo: `overflow-x:clip`, imagens max-width:100%. Textos/preços/funcionalidades/integrações intactos.
- Deployment dpl_7sqKm3TyiEyiHvvNqoy8EH6DdRT7 READY; verificado 200 e CSS/JS novos no HTML servido; node --check ok.

## Nova copy do hero 2026-12-13
- Só hero alterado: eyebrow "Aulas particulares online · Ao vivo", H1 "O mundo fala muitos idiomas. / Você também pode." (2ª frase dourada itálica), descrição em 2 parágrafos (5 idiomas, mestre, carreira/viagens/vida no exterior), CTA "Agendar aula experimental gratuita" (#agendar), secundário "Conhecer os idiomas" (#idiomas), microtexto sem compromisso/sem cartão.
- Chips de formação/experiência mantidos (removido só o chip duplicado "Aula teste grátis"); linha de trajetória e seletor "Quero aprender:" mantidos. Foto/globo/paleta/fontes/animações intactos; H1 com text-wrap:balance, lead text-wrap:pretty.
- Traduções naturais ES/EN/PL/IT das 8 strings novas nos lang-*.json (ex.: EN "The world speaks many languages. / So can you."). Demais secções intactas.
- Publicado e verificado 200 em / e nos 4 lang-*.json, copy nova presente no HTML/JSON servidos.

## GitHub + Vercel 2026-12-13
- Repositório privado: https://github.com/elbiogomes1717-hash/Kassia-Idiomas (branch main), conectado ao projeto Vercel kasia-idiomas existente; push na main publica em kasia-idiomas.vercel.app.
- Imagens guardadas em `assets/*.b64` (o conector GitHub só aceita texto); o `vercel.json` descodifica-as no build para hero-kasia-blazer.webp, hero-kasia.jpg e portrait.jpg.
