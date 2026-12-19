# Cakes da Joi

Cardápio digital da confeitaria Cakes da Joi. Os pedidos são enviados pelo WhatsApp.

## Como o cardápio é atualizado

O site lê a planilha "Cardápio Cakes da Joi" no Google Drive (o ID dela está em `config.js`):

- aba **Produtos**: um produto por linha (disponível hoje, categoria, nome, descrição, tamanho, preço, sabores e links das fotos);
- aba **Loja**: nome, textos da capa, foto de capa, WhatsApp, aviso do dia, pausa de pedidos, formas de pagamento e tema de cores (Rosa e chocolate, Natal, Páscoa, Dia das Mães, Dia dos Namorados, São João, Aniversário, ou cores próprias);
- aba **Como usar**: o passo a passo para o dono.

A planilha precisa estar visível para "qualquer pessoa com o link" (só leitura). As fotos novas vão na pasta "Fotos do cardápio Cakes da Joi" do Drive, que também é pública para leitura.

Se `sheetId` em `config.js` ficar vazio, o site mostra o cardápio fixo que está no `index.html`.
