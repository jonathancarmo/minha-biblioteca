# Minha Biblioteca v0.1.3
Substitua index.html na raiz do GitHub Pages. Não há alteração no backend.
- Visor horizontal com linha central; recorte visual apenas (ZXing continua lendo o quadro completo).
- Normalização ISBN-10/13 com dígito verificador.
- Fallback direto Open Library e Google Books quando nenhum registro válido via BrasilAPI.
- Exportação de eventos de carregamento de capas; não implica conferência da edição.
Teste no Safari os quatro ISBNs estrangeiros da sessão anterior, Sétimo e Um defeito de cor, além de leitura de códigos pequenos. As APIs diretas e o visor precisam de homologação real; CORS e cotas podem limitar consultas. Nenhum livro é gravado na base nesta versão.
