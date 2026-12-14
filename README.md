# Minha Biblioteca v0.2.0 — Inventário digital

## Instalação
1. Faça uma cópia de segurança da planilha e do projeto Apps Script anterior. Use inicialmente uma cópia de teste da planilha (sem exemplares reais). O esquema é aditivo: mantém cabeçalhos antigos e acrescenta campos. Não migra exemplares antigos com códigos já atribuídos.
2. No Apps Script vinculado à planilha de teste, substitua Code.gs pelo arquivo deste pacote. Não precisa alterar o HTML antigo, que não será utilizado. Execute configurarInventario manualmente e autorize Sheets e Drive. Copie o token privado do registro de execução; não compartilhe nem publique esse token. A pasta de fotos é privada por padrão. Execute cadastrarMapaPreliminar opcionalmente.
3. Crie uma implantação de aplicativo web, executar como Eu, acesso Qualquer pessoa (inclusive sem login). Esse acesso é necessário para o frontend externo; o endpoint de escrita exige o token secreto em cada POST. Se sua conta não permitir essa opção, não prossiga com publicação aberta alternativa. Não publique a planilha nem a pasta de fotos. O token não fica no GitHub nem é persistido pelo aplicativo; será digitado a cada recarga. A URL é persistida localmente. Use somente dispositivos confiáveis. Esta é uma integração administrativa de usuário único, não um sistema de autenticação de convidados. Para revogar, remova a propriedade INVENTORY_TOKEN no Apps Script e execute configurarInventario novamente.
4. Substitua index.html na raiz do GitHub Pages existente. Não envie Code.gs, dados, logs ou token ao repositório público. Abra diretamente no Safari. Cole URL /exec e token na seção Conexão privada e conecte.
5. Teste o status e a gravação antes de iniciar o inventário real. A integração via POST simples e redirecionamento do ContentService depende do comportamento CORS do navegador e da implantação. Caso falhe, não comece a catalogação em massa; exporte diagnóstico e informe o erro. A fila local não equivale a backup permanente.

## Operação
- Bipe e confirme, ou habilite registro automático para ISBNs novos identificados. O bip de leitura é distinto temporalmente do bip de confirmação de gravação; o status de sincronização e o contador confirmado são a referência.
- ISBN não encontrado pode ser registrado sem título. Sem ISBN, informe título ou foto de identificação. Foto é comprimida no navegador e enviada à pasta privada; aguarde o processamento antes de registrar.
- Para outro exemplar do mesmo ISBN, use o botão de rearmar ou consulta manual e confirme a duplicidade. O mesmo ISBN corresponde a uma edição; cada exemplar recebe UUID independente. Não há etiqueta, localização nem categoria obrigatórias.
- A fila local preserva registros não confirmados quando há falha de rede, mas depende do armazenamento do navegador. Não limpe o navegador nem troque de base enquanto existirem pendências. Sincronize antes de sair. O servidor usa UUID para impedir duplicações em novas tentativas. Desfazer cancela o último exemplar confirmado da sessão ou remove o último da fila; preserva a edição bibliográfica.
- Capas são registradas se já tiverem carregado antes de salvar; caso contrário, entram na curadoria. Fotos próprias são evidências privadas, não URLs públicas.
- As abas LIVROS_TAGS, COLECOES e AUDITORIA estão preparadas para enriquecimento posterior. A interface de curadoria não faz parte desta versão.

## Homologação
Teste conexão, contagem inicial, registro comum, registro automático, duplicidade, ISBN desconhecido, livro sem ISBN com foto, sincronização após perda de rede, repetição do mesmo UUID, desfazer e persistência após recarregar. Confira LIVROS e EXEMPLARES e confirme que código e localização permanecem vazios. Teste token incorreto. Só depois replique na base real. Não transfira a fila local de teste para produção.

## Limitações
Sintaxe JavaScript verificada localmente. Não houve publicação nem teste real de Apps Script, CORS, câmera ou Drive nesta versão. Mapa inferior é preliminar; carga estrutural não avaliada. O número do acervo é aberto, sem meta fixa.
