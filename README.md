# Minha Biblioteca v0.2.1 — Inventário imersivo

## Atualização da instalação existente
1. Antes de atualizar, sincronize a fila local da v0.2.0 e faça uma cópia de segurança da planilha e do código. Não limpe os dados do Safari. A chave da fila anterior foi mantida para compatibilidade; não troque de base com registros pendentes.
2. Na planilha original, abra Extensões > Apps Script e substitua Code.gs pelo arquivo novo. Salve e execute `configurarInventario`. A migração acrescenta `fotos_evidencia_json` no fim de EXEMPLARES e preserva as linhas antigas, token e pasta de fotos. Autorize o acesso caso solicitado. `cadastrarMapaPreliminar` é opcional; cadastra 35 espaços sem atribuir exemplares.
3. Em Implantar > Gerenciar implantações, edite a implantação existente, escolha Nova versão e implante. Mantenha executar como Eu e acesso Qualquer pessoa (endpoint protegido por token privado). Assim a URL /exec permanece a mesma. Nunca publique token ou planilha. Não publique o Code.gs no GitHub.
4. Substitua index.html no GitHub Pages e faça commit. Abra no Safari, confirme v0.2.1 e entre em Ajustes > Conexão privada. Informe o token e conecte. Não é preciso criar nova base.

## Operação
- Tela de inventário compacta: câmera, contadores, ficha, botões e status; configurações e histórico em painéis separados. Zoom 1× e 2× e lanterna se suportada. Leitor e consultas da versão anterior preservados.
- Registro automático opcional, para ISBN novo identificado. O bip de leitura (880 Hz) não é confirmação de gravação. Sucesso confirmado: tom mais agudo; duplicidade: tom intermediário; falha: tom grave. Confie também no contador oficial e status. A ficha do último registro fica visível após sincronização.
- Sem ISBN: abra o painel, fotografe até três imagens (capa, folha de rosto, créditos) usando o seletor de câmera nativo. É possível remover fotos antes de salvar. Título e ISBN são opcionais quando há foto; sem foto, informe título ou ISBN válido. O leitor é interrompido durante captura e retomado após salvar, se estava ativo. O navegador pode exigir toque em Iniciar câmera novamente.
- As fotos são comprimidas localmente, com lado maior de até 1800 px. São vinculadas ao exemplar em EXEMPLARES.fotos_evidencia_json; o primeiro arquivo também é registrado em LIVROS.foto_drive_id para novas edições. A pasta permanece privada. Fotos de exemplares repetidos também são preservadas.
- Fila local usa localStorage e tem limite do navegador; caso a gravação local falhe, a interface mantém o cadastro em edição. Sincronize frequentemente, especialmente fotos. Não é um backup permanente. A gravação é idempotente por UUID de exemplar e nome de arquivo de evidência. Registros antigos com uma única foto continuam aceitos. O histórico é da sessão aberta, não de todo o acervo.
- Nenhuma etiqueta, categoria ou localização exigida. Pendências de curadoria permanecem registradas. Não há meta fixa de quantidade.

## Homologação
Verificar tela sem rolagem no iPhone, modo automático e confirmação, ficha após salvar, histórico, zoom/lanterna, token incorreto, cadastro de foto única e múltiplas, título sem foto, ISBN manual inválido, persistência da fila após falha de conexão, reenvio e ausência de duplicação, cancelamento, fotos privadas e associação na planilha. Testar a reativação da câmera após captura. Não iniciar inventário em massa até confirmar essas operações.

## Limitações
Validação estática local de JavaScript; não houve execução real no Safari nem implantação Apps Script nesta revisão. Captura usa seletor nativo, não câmera fotográfica personalizada. Áudio e retomada automática dependem do Safari. A ficha compacta limita títulos longos; edição exibe o título completo. Não há OCR nem classificação automática nesta versão. A migração não altera registros existentes. O mapa é preliminar.
