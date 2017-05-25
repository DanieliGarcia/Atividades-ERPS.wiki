
## NOME
Enturmar Aluno

### DESCRIÇÃO
Efetua a inclusão do aluno em uma turma

### ATORES
1. Funcionário da Secretaria

### PRÉ CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Aluno)
2. [Cadastrar Turma](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)

### FLUXO PRINCIPAL
01. Usuário acessa a tela de enturmação
02. Sistema mostra a seleção de turmas (apenas do ano letivo atual)
03. Usuário seleciona turma desejada
04. Sistema vai exibir aluno já enturmados naquela turma (se houve)
05. Usuário seleciona consulta de alunos
06. Sistema exibe tela de consultas daquele curso
07. Usuário seleciona alunos a ser enturmado e clica no botão enturmar
08. Validar RN1
09. Validar RN2
10. Validar RN3
11. Sistema fecha a tela de consulta
12. Sistema vai atualizar a tela de enturmação
13. Sistema atualiza o total de alunos matriculados

### FLUXOS ALTERNATIVOS
**{Fluxo Alternativo}**

1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**
1. {Nome}
2. {Turno}
3. {Curso}
4. {Disciplina}
5. {Ano Letivo}

### REGRAS DE NEGÓCIO
**(RN1)** Valida limite de alunos por turma
 - Sistema deve consultar o numero maximo de alunos por turma
**(RN2)** Valida dependência da biblioteca
 - Sistema não deve permitir a enturmação de alunos que possuem débitos na biblioteca
**(RN3)** Valida dependência financeira
- Sistema não deve permitir a enturmação de alunos que possuem débitos financeiros
