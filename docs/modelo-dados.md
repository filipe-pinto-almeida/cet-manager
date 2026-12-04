# TipoAtividade

- Id: identifica o tipo.
- Nome categoria: indica o tipo, como Teste ou Trabalho prático.


# Atividade
- Id: identifica cada atividade de forma única e não se pode repetir.
- Título: nome curto que identifica a atividade.
- Data: dia em que acontece a atividade.
- Hora: hora em que acontece a atividade.
- Descrição: detalhes e notas adicionais sobre a atividade.
- Plataforma: local ou meio de entrega do trabalho.
- TipoAtividadeId: guarda o Id do tipo escolhido na tabela TipoAtividade.
- UtilizadorId: guarda o Id do utilizador a quem pertence a atividade.
- CodigoUC: código da UC a que pertence o teste ou o trabalho.

# Utilizador
- Id: identifica cada utilizador.
- Nome de utilizador
- Palavra-passe
- Email
- Curso

# Aviso
- Id
- Canal: mostrado o meio que sera envido o aviso
- Data: dia em que deve ser enviado aquele lembrete.
- Hora aviso: hora escolhida pelo utilizador para receber aquele lembrete
- Mensagem: Mesagem automatica criada pelo sitema de aviso
- AtividadeId: guarda o Id da atividade a que este aviso pertence.

# Agenda
- Agenda do mês
- Agenda semanal
- Compromissos do dia

# UnidadeCurricular
- Código: código oficial que identifica cada UC de forma única.
- Nome: nome da UC identificada pelo código.

# pagamentos
- Mes de pagamentos
- subsdido de almoço
- subsidio de transport/ passe
- bolsa de formaçao
- data de pagamento

