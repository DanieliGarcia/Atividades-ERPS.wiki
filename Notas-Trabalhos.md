
## NOME
Notas Trabalho

### DESCRIÇÃO
Efetua a inclusão de notas do aluno 

### ATORES
1. Funcionário da Secretaria
2. Professores

### PRÉ CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Aluno)
2. [Cadastrar Turma](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. [Enturmar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)
4. [Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)

### FLUXO PRINCIPAL
01. Usuário acessa a tela de lançar notas
02. Sistema mostra a seleção de turmas (apenas do ano letivo atual)
03. Usuário seleciona turma desejada
04. Sistema vai exibir aluno já enturmados naquela turma
05. Usuário seleciona consulta de alunos
06. Sistema exibe tela de consultas de alunos daquele curso
07. Usuário seleciona alunos que deseja digitar a nota
08. Validar RN (Valida se o aluno esta vinculado a turma)
09. Sistema mostra as disciplinas cadastradas para a turma
10. O Usuário seleciona a disciplina que deseja inserir a nota
11. Validar RN2 (Valida se o aluno esta vinculado a disciplina)
12. O sistema exibe a opção para escolha do bimestre
13. O Usuário escolhe qual bimestre deseja inserir a nota
14. O Usuário digita qual a nota do aluno.
15. Validar RN3 (Valida se a nota digitada não é nula)
16. O sistema exibe uma tela de confirmação da nota digitada
17. O usuário pode escolher entre
09. Validar RN2 (Valida dependência da biblioteca)
10. Validar RN3 (Valida dependência financeira)
11. Sistema fecha a tela de consulta
12. Sistema vai atualizar a tela de enturmação
13. Sistema atualiza o total de alunos matriculados

### FLUXOS ALTERNATIVOS
**Fluxo Alternativo - Passo 08 (Valida limite de alunos por turma)**

1. Usuário seleciona mais alunos que permite o cadastro da turma
2. O sistema exibe uma mensagem "Limite de aluno por turma ultrapassado"
3. O sistema não efetua a enturmação

**Fluxo Alternativo - Passo 09 (Valida dependência da biblioteca)**

1. Usuário seleciona um alunos que permite o cadastro da turma (VER)
2. O sistema exibe uma mensagem "Limite de aluno por turma ultrapassado"
3. O sistema não efetua a enturmação

**Fluxo Alternativo - Passo 10 (Valida dependência financeira)**

1. Usuário seleciona um alunos que permite o cadastro da turma (VER)
2. O sistema exibe uma mensagem "Limite de aluno por turma ultrapassado"
3. O sistema não efetua a enturmação

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**
1. [TURMA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
2. [ALUNO](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. DATA
4. FUNCIONÁRIO


### REGRAS DE NEGÓCIO
**(RN1)** Valida limite de alunos por turma
 - Sistema deve consultar o numero maximo de alunos por turma
 - Se o limite for ultrapassado o sistema deve informar
**(RN2)** Valida dependência da biblioteca
 - Sistema não deve permitir a enturmação de alunos que possuem débitos na biblioteca
**(RN3)** Valida dependência financeira
- Sistema não deve permitir a enturmação de alunos que possuem débitos financeiros
