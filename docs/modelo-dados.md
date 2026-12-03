# TipoAtividade

- Id: identifica o tipo.
- Nome: indica o tipo, como Teste ou Trabalho prático.
- tipo
- aviso
# Atividade
- Id: identifica cada atividade de forma única e não se pode repetir.
- Título: nome curto que identifica a atividade.
- Data: dia em que acontece a atividade.
- Hora: hora em que acontece a atividade.
- Descrição: detalhes e notas adicionais sobre a atividade.
- Plataforma: local ou meio de entrega do trabalho.
- TipoAtividadeId: guarda o Id do tipo escolhido na tabela TipoAtividade.
- UtilizadorId: guarda o Id do utilizador a quem pertence a atividade.
- CodigoUC: Codigo da uc a que o teste ou trabalho correspondem

# Utilizador
- Id: identifica cada utilizador.
- Nome de utilizador
- password
- email
- curso

# Aviso
- id
- email
- data
- messagem "Teste ou trabalho pratico"
- AtividadeId: guarda o Id da atividade a que este aviso pertence.
# Agenda

# UnidadeCurricular
- Código:código oficial que identifica cada UC de forma única.
- Nome: Nome da UC a que corresponde o codigo




