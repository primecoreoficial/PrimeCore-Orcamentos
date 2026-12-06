# PrimeCore — Calculadora de Orçamentos

Calculadora web simples para montar orçamentos da PrimeCore e imprimir/salvar em PDF.

## Como usar
1. Abra a página publicada ou o arquivo `index.html` no navegador.
2. Preencha os dados do cliente e do orçamento.
3. Adicione os serviços/produtos, quantidades e preços.
4. Informe a quilometragem total de busca e entrega (ida + volta) e, se necessário, uma taxa adicional.
5. Clique em **Gerar PDF / Imprimir** e escolha **Salvar como PDF** no navegador.

## Cálculo de deslocamento
- Consumo configurado: 9 km/L.
- Preço configurado: R$ 3,90/L.
- Combustível = quilômetros totais ÷ 9 × 3,90.
- A taxa adicional é somada separadamente e pode ser usada para cobrir outros custos de deslocamento.

## Logo
Use o campo de upload no cabeçalho para selecionar a logo no dispositivo. A imagem selecionada aparece na impressão. O arquivo não é enviado a um servidor.

## Publicar com GitHub Pages
No repositório, abra **Settings → Pages**. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/(root)`, depois salve. Aguarde a publicação indicada pelo GitHub Pages.

A página deverá ficar disponível em:
https://primecoreoficial.github.io/PrimeCore-Orcamentos/

## Observações
- Projeto estático, sem backend e sem dependências externas.
- Os dados do orçamento permanecem no navegador; não há armazenamento ou envio automático.
- Confira os valores e os dados antes de entregar o PDF.
