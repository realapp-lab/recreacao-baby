# Gestão Escolar — várias instituições

## Preparação e publicação

1. Configure `firebase-config.js` com o app Web do Firebase que será compartilhado pelas instituições.
2. No Firebase Authentication, habilite o provedor **E-mail/senha** e crie o Firestore.
3. Publique integralmente as regras de `firestore.rules` no mesmo projeto Firebase **antes** de publicar o aplicativo.
4. Publique todos os arquivos deste pacote em HTTPS (GitHub Pages ou Firebase Hosting).

Cada escola nova terá um espaço de dados próprio, identificado pelo UID da conta da direção no Firebase Authentication. Alunos, agenda, calendário, boletins, mensalidades e disciplinas ficam em caminhos separados; as regras impedem leitura ou gravação cruzada entre instituições.

**Instalação existente:** a primeira entrada da direção antiga copia alunos, agenda, eventos, boletins e mensalidades para o novo espaço, sem apagar os documentos de origem. Faça um backup antes da atualização e mantenha o mesmo projeto Firebase. A migração precisa dos documentos antigos `dir`/`resp` e das regras novas publicadas; se os dados anteriores eram apenas locais no navegador, eles não são importados automaticamente.

## Cadastro e acesso

Na tela inicial, toque em **Cadastrar uma escola** e informe o nome da instituição, o nome da direção, e-mail e senha. O e-mail e a senha serão o acesso da direção; o mesmo e-mail identifica a instituição para os responsáveis. Cada endereço pode cadastrar uma instituição.

A direção cadastra os alunos dentro do próprio espaço. Cada nova matrícula é formada pela sigla exclusiva da escola + ano + sequência de quatro dígitos. Exemplo: **Recreação Baby → RB2026-0001**. A sigla é sugerida a partir do nome no cadastro da instituição; se já estiver em uso, escolha uma variação exclusiva.

**Responsáveis não selecionam nem digitam e-mail da escola.** Informam somente a matrícula completa, e o sistema localiza a instituição pela sigla registrada. A senha inicial é a própria matrícula. No aplicativo, o responsável pode alterá-la em **🔒 Alterar senha**; depois, continua usando a matrícula como usuário e a nova senha para entrar. Se a matrícula antiga não tinha sigla, a direção verá um aviso após a conversão e deve compartilhar a nova matrícula com a família.

Na primeira entrada da direção após esta atualização, matrículas antigas sem sigla são convertidas automaticamente para o padrão da escola, e novos acessos de responsáveis são preparados com a nova matrícula como senha inicial. A direção deve comunicar a matrícula atualizada às famílias; a senha pode ser trocada pelo responsável após entrar. Os registros originais da migração permanecem no banco.

## Calendário

Feriados nacionais e datas comemorativas aparecem automaticamente no ano selecionado. A direção pode salvar as sugestões no calendário da escola. Carnaval, Paixão de Cristo e Corpus Christi aparecem como recessos sugeridos; feriados estaduais/municipais e calendário específico devem ser conferidos e cadastrados pela instituição.

## Segurança e privacidade

- Faça backup regular e revise as regras de acesso antes de cadastrar dados reais de crianças.
- As senhas da direção são gerenciadas pelo Firebase Authentication; o aplicativo não grava senhas em texto no Firestore.
- A sigla da matrícula é consultada pontualmente para localizar a escola; a consulta não permite listar instituições. Os registros dos alunos e os dados financeiros permanecem isolados por instituição.
- Para uso real, avalie confirmação de e-mail, política de senha forte, autenticação multifator para a direção e conformidade com a LGPD.

## Arquivos

`index.html` contém a aplicação; `firebase-config.js`, a configuração Web do Firebase; `firestore.rules`, as regras de isolamento; `manifest.json`, `sw.js` e `icons/`, os recursos da instalação PWA. A logo da escola está em `icons/logo-escola.png` e também foi aplicada aos ícones instaláveis.
