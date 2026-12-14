# Minha Biblioteca v0.1.2
Substitua index.html na raiz do GitHub Pages. Abra no Safari, recarregue a página. Não altera Sheets ou Apps Script. Teste os mesmos 10 ISBNs, depois 20 novos.
- Câmera: seleção de dispositivo após autorização, tentativa de foco contínuo se anunciado, zoom se disponível, resolução ideal 1920×1080. O Safari pode não expor foco ou lentes; não há garantia de macro.
- Resultados: ficha consolidada, capa retornada ou tentativa por ISBN na Open Library, diagnóstico recolhido. Confira autoria, ano, formato e imagem; a CBL pode misturar colaboradores e autores. Não há cadastro definitivo.
- Consultas simultâneas, limite de 5 s por provedor, cache da sessão e deduplicação de requisições em andamento. O mesmo ISBN consecutivo não gera novo evento de scan até ler outro ISBN ou recarregar (laboratório, não cadastro de exemplares).
- Exportação JSON inclui diagnóstico da câmera. Nenhum dado gravado na base definitiva.
- Validação local: sintaxe JS; execução real e imagens dependem da homologação no iPhone.
