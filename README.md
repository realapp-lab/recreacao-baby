# Recreação Baby — aplicativo para várias instituições

Aplicativo web/PWA de agenda escolar, calendário, boletim pedagógico, mensalidades e comunicação com famílias. Cada instituição se cadastra com a própria conta de direção e mantém seus registros separados no Firestore.

Antes de publicar, configure o Firebase, habilite o login por e-mail/senha e aplique `firestore.rules`. Novos alunos recebem matrícula com a sigla exclusiva da escola, ano e sequência (ex.: **RB2026-0001** para Recreação Baby). O responsável entra informando somente a matrícula: o sistema localiza a instituição pela sigla. A senha inicial é a matrícula e pode ser alterada dentro do app; depois, a matrícula continua como usuário. Na primeira entrada da direção após a atualização, matrículas antigas sem sigla são convertidas para o novo formato; a direção deve informar a nova matrícula às famílias. Consulte `LEIA-ME.md` para detalhes de implantação e acesso.

O calendário inclui feriados nacionais e datas comemorativas brasileiras; feriados locais e decisões próprias da escola devem ser verificados pela direção. Faça backup e revise a segurança/LGPD antes de cadastrar dados reais de crianças.
