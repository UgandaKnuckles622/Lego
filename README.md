[README.md](https://github.com/user-attachments/files/36297597/README.md)
# LEGO Inventory v1

Aplicativo web estático para Android/Chrome.

## Recursos
- Identificação de uma peça por fotografia com Brickognize.
- Sugestões de identificação; confirmação humana antes de salvar.
- Cadastro manual.
- Inventário local em IndexedDB.
- Ajuste de quantidades e remoção.
- Exportação CSV `part_num,color_id,quantity`.
- Backup/restauração JSON.
- PWA instalável quando servido por HTTPS.

## Como testar
A forma mais confiável é publicar esta pasta em um host estático HTTPS gratuito, por exemplo GitHub Pages:
1. Crie um repositório público no GitHub.
2. Envie `index.html`, `manifest.webmanifest` e `sw.js` para a raiz.
3. Em Settings > Pages, habilite a publicação da branch principal / root.
4. Abra o endereço HTTPS gerado no Chrome do Android.
5. Menu ⋮ > Instalar app (ou Adicionar à tela inicial).

Também é possível abrir `index.html` localmente para testar a interface, mas a câmera, IndexedDB e a chamada externa podem variar conforme o navegador e o contexto `file://`. Para uso completo, prefira HTTPS.

## Reconhecimento
A aplicação envia a fotografia selecionada para `https://api.brickognize.com/predict/` usando o campo multipart `query_image`. O inventário nunca é enviado: ele fica no IndexedDB do navegador. O reconhecimento é de uma peça por fotografia nesta primeira versão.

## Cores
O app pede confirmação manual do ID numérico de cor do Rebrickable. A resposta de reconhecimento pode sugerir nomes de cores, mas ainda não há correspondência automática validada para os IDs de cor Rebrickable.

## Privacidade e limites
- As fotos só são enviadas ao Brickognize quando o usuário toca em “Reconhecer peça”.
- As fotos não são guardadas no inventário.
- Os dados locais ficam no armazenamento do navegador; limpar dados do site pode apagá-los. Use o backup JSON regularmente.
- O serviço Brickognize é externo e sua disponibilidade/política de uso pode mudar.
- Não há login, conta, sincronização em nuvem ou conexão automática à conta Rebrickable.
