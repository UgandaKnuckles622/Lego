[README.md](https://github.com/user-attachments/files/36301885/README.md)
# LEGO Inventory v2.0

Aplicativo web estático/PWA para catálogo local de peças LEGO.

## Publicação
Substitua os arquivos da raiz do repositório GitHub Pages pelos arquivos desta pasta, mantendo a estrutura `icons/`. Depois aguarde a publicação do Pages.

## Novidades
- Tema escuro azul minimalista.
- Separação experimental de vários objetos de uma foto por componentes conectados/contraste.
- Envio sequencial dos recortes ao Brickognize.
- Adição automática para confiança reportada >= 72%; casos incertos ou sem resultado ficam para revisão.
- Cor informada uma vez por lote e aplicada aos recortes.
- Mantém o banco IndexedDB `lego_inventory_db_v1` e a estrutura de dados da versão anterior.
- Mantém CSV `part_num,color_id,quantity` e backup/restauração JSON.
- Manifesto com ícones 192x192 e 512x512 para melhorar compatibilidade de instalação PWA.

## Limitações importantes
Este reconhecimento em lote é experimental. A segmentação por contraste pode unir peças próximas, separar sombras ou perder peças brancas/translúcidas sobre fundo branco. O Brickognize recebe uma requisição por recorte; não há garantia de que o serviço aceite lotes muito grandes sem limitação ou que todas as peças sejam identificadas corretamente. Recomenda-se validar primeiro com uma imagem de 10–20 peças, depois aumentar o lote. Para peças brancas, transparentes ou com pouco contraste, use fundo escuro fosco.

O valor de confiança depende da resposta do Brickognize e não é uma medida de precisão validada. A aplicação não garante que 72% signifique identificação correta.

## Privacidade
As fotos/crops só são enviados ao Brickognize quando o usuário inicia o reconhecimento. O inventário permanece no IndexedDB local do navegador. Faça backup JSON periodicamente.


## Versão 2.1 — identificação de cor por peça

A leitura em lote agora solicita também previsões de cor para cada recorte, quando retornadas pela API Brickognize. Resultados com confiança suficiente para peça e cor são adicionados automaticamente. Quando a cor não é retornada, não tem ID numérico ou a confiança é baixa, o item vai para revisão e permite escolher uma sugestão ou digitar o ID de cor do Rebrickable. O campo de cor padrão do lote é opcional e funciona apenas como alternativa quando a API não retorna sugestões de cor.

**Atenção:** a documentação pública do Brickognize descreve IDs de cor retornados pela própria API, mas não garante explicitamente que sejam IDs Rebrickable. Por isso, confira a correspondência exibida antes de confiar na inclusão automática. A resposta da API pode variar; se ela não fornecer o campo `colors`, o app solicitará revisão ou usará a cor padrão opcional.


## Versão 2.2
- Segmentação adaptativa baseada na diferença de cor em relação ao fundo estimado pelas bordas da foto.
- Tratamento morfológico leve para reduzir falhas e ruídos na máscara.
- Sensibilidade configurável e recortes com margem ampliada.
- Para peças brancas ou translúcidas, utilizar fundo escuro contrastante.
