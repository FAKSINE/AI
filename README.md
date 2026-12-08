# Cardápio Digital — Modelo base (v6.2.2)

Modelo de cardápio digital para hamburgueria, pronto para adaptar para cada cliente.

**Site ao vivo:** https://faksine.github.io/sites-e-cardapios-digitais/

**Versão:** v6.2.2 (a que está no ar). A hamburgueria do exemplo é fictícia ("Smash do Bairro", Guarulhos — SP).

## O que tem neste repositório

- `index.html` — o site inteiro em um único arquivo.
- `README.md` — este arquivo.

## Como o cardápio funciona

O cliente abre o link (ou QR Code), escolhe os pratos, marca o ponto da carne e os adicionais, e manda o pedido pronto no WhatsApp da loja, sem baixar aplicativo. A taxa de entrega e o prazo aparecem antes de fechar o pedido. As bebidas têm escolha de sabor direto no cardápio. Tem também a política de privacidade (LGPD) e as opções de alergênicos.

## Como trocar os dados da loja

Tudo se troca dentro do `index.html`. Dá para editar aqui mesmo no GitHub: abra o arquivo, clique no lápis, procure o texto, troque e salve.

**Número do WhatsApp** — é para onde vão os pedidos. Hoje está um número fictício de exemplo.
Procure por:

`var WHATSAPP_NUMBER = "5511999999999"; // FICTÍCIO — trocar pelo número do cliente`

Troque `5511999999999` pelo número real, com DDI + DDD e só números (ex.: 5511912345678). Só existe um lugar para trocar.

**Nome da loja** — procure por `Smash do Bairro` e troque pelo nome da loja do cliente, em todos os lugares onde aparecer (título da página e cabeçalho).

**Preços** — os preços estão em centavos, no script do final do arquivo. Ex.: `price: 2490` significa R$ 24,90. Procure por `price:` na lista de pratos e troque os valores. Os adicionais também estão em centavos (ex.: bacon `600` = R$ 6,00). O combo tem preço próprio: `COMBO_PRICE = 1490`.

**Taxa de entrega, prazo e cidade** — procure por:

`var DELIVERY = { fee: 500, timeMin: 30, timeMax: 50, area: "Guarulhos — SP" };`

`fee` é a taxa em centavos (500 = R$ 5,00), `timeMin` e `timeMax` são o prazo em minutos e `area` é a cidade.

**Razão social e CNPJ** — procure por `Smash do Bairro Lanches Ltda. (empresa fictícia, só para demonstração deste modelo), CNPJ 00.000.000/0001-00 (fictício)` dentro da política de privacidade e troque pelos dados reais da loja.

## Como trocar as fotos (atenção)

As 9 fotos (foto do topo + 8 pratos) estão **dentro** do `index.html`, embutidas como um texto enorme que começa com `data:image/jpeg;base64`. **Não há arquivos de foto (JPG) neste repositório** — então não adianta enviar um JPG aqui.

Para trocar uma foto, é preciso gerar o arquivo de novo com a foto nova. Peça para o Muse fazer isso: ele gera o `index.html` novo e publica aqui. Não tente colar uma foto no meio do arquivo.

## Para cada cliente novo

Não mostre este modelo com os dados do "Smash do Bairro". Primeiro troque nome, WhatsApp, preços, taxa, cidade, razão social/CNPJ e fotos pelos dados reais do cliente. Depois é só mostrar o link.
