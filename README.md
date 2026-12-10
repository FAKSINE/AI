# Cardápio Digital — Modelo base (v7.1.5)

Modelo de cardápio digital para hamburgueria, pronto para adaptar para cada cliente.

**Site ao vivo:** https://faksine.github.io/sites-e-cardapios-digitais/

**Versão:** v7.1.5 (a que está no ar). Carimbo: FAKSINE · Template v7.1.5 · cb738663. A hamburgueria do exemplo é fictícia (Smash do Bairro, Guarulhos — SP).

## O que tem neste repositório

- `index.html` — o site inteiro em um único arquivo.
- `README.md` — este arquivo.

## Como o cardápio funciona

O cliente abre o link (ou QR Code), escolhe os pratos, marca o ponto da carne e os adicionais, e manda o pedido pronto no WhatsApp da loja, sem baixar aplicativo. A taxa de entrega e o prazo aparecem antes de fechar o pedido. As bebidas têm escolha de sabor direto no cardápio. Tem também a política de privacidade (LGPD) e as opções de alergênicos.

## Como trocar os dados da loja

Os dados da loja **não** ficam em literais editáveis dentro do `index.html`: eles vivem nos blocos CONFIG e CATALOG, gerados pelo build (`v7/build/build.py`) a partir dos arquivos do cliente. **Não edite literais no `index.html`** — qualquer edição direta seria sobrescrita na próxima geração e pode quebrar o arquivo.

Para trocar os dados, peça para o Muse regenerar o `index.html` com os dados do cliente:

- **Nome da loja** — o nome vai para o título da página, o cabeçalho, a faixa de entrega, a política de privacidade e a mensagem do WhatsApp.
- **Número do WhatsApp** — é para onde vão os pedidos. Hoje está um número fictício de exemplo. O número real vai em `CONFIG.whatsapp`, com DDI + DDD e só números (ex.: 5511912345678). Só existe um lugar para trocar.
- **Preços** — os preços ficam no CATALOG, em centavos. Ex.: `price: 2490` significa R$ 24,90. Os adicionais também estão em centavos (ex.: bacon `600` = R$ 6,00). O combo tem preço próprio.
- **Taxa de entrega, prazo e cidade** — ficam em `CONFIG.delivery`: a taxa em centavos (500 = R$ 5,00), o prazo em minutos e a cidade/área de entrega.
- **Razão social e CNPJ** — ficam na política de privacidade, dentro do CONFIG. Hoje estão os dados fictícios do exemplo ("Smash do Bairro Lanches Ltda. (empresa fictícia, só para demonstração deste modelo), CNPJ 00.000.000/0001-00 (fictício)") — troque pelos dados reais da loja.

## Como trocar as fotos (atenção)

As 9 fotos (foto do topo + 8 pratos) estão **dentro** do `index.html`, embutidas como um texto enorme que começa com `data:image/jpeg;base64`. **Não há arquivos de foto (JPG) neste repositório** — então não adianta enviar um JPG aqui.

Para trocar uma foto, é preciso gerar o arquivo de novo com a foto nova. Peça para o Muse fazer isso: ele gera o `index.html` novo e publica aqui. Não tente colar uma foto no meio do arquivo.

## Para cada cliente novo

Não mostre este modelo com os dados do "Smash do Bairro". Primeiro troque nome, WhatsApp, preços, taxa, cidade, razão social/CNPJ e fotos pelos dados reais do cliente. Depois é só mostrar o link.
