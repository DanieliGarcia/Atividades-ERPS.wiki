## NOME
Notas Trabalho

### DESCRIÇÃO
Efetua a inclusão de notas  de avaliações do aluno 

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
08. Validar RN1 (Valida se o aluno esta vinculado a turma)
09. Sistema mostra as disciplinas cadastradas para a turma
10. O Usuário seleciona a disciplina que deseja inserir a nota
11. Validar RN2 (Valida se o aluno esta vinculado a disciplina)
12. O sistema exibe a opção para escolha do bimestre
13. O Usuário escolhe qual bimestre deseja inserir a nota
14. O Usuário escolhe o bimestre em que deseja inserir a nota e confirma
15. O sistema exibe a listagem das avaliações cadastrados para a disciplina
16. Validar RN3 (Valida as avaliações cadastrados para a disciplina)
16. O Usuário escolhe a avaliação em que deseja inserir a nota do aluno
17. O Usuário confirma a seleção da avaliação em que deseja inserir a nota
18. Validar RN4 (Valida se a data de digitação é permitida)
19. O sistema apresenta um campo onde o usuário pode digitar a nota que deseja inserir. 
20. O Usuário digita qual a nota do aluno.
21. Validar RN5 (Valida se a nota digitada não é nula)
22. O sistema exibe uma tela de confirmação da nota digitada
23. O sistema exibe uma tela com opção para o usuário digitar uma observação adicional a nota.
24. O sistema fecha a tela de observações.
25. O usuário pode escolher entre confirmar a nota do aluno, editar a nota do aluno ou cancelar
26. O sistema exibe uma tela onde o usuário pode escolher digitar nova nota ou cancelar.
27. O Usuário seleciona a opção de digitar nova nota o sistema volta para a opção 13
28. O usuário escolhe a opção cancelar o sistema fecha a tela de digitação de notas
29. Sistema vai atualizar a tela de notas de avaliação


### FLUXOS ALTERNATIVOS
**Fluxo Alternativo - Passo 08 (Valida se o aluno esta vinculado a turma)**

1. Usuário seleciona o alunos porém ele não está vinculado a turma
2. O sistema exibe uma mensagem "O aluno não está vinculado a turma selecionada"
3. O sistema não efetua a seleção do aluno

**Fluxo Alternativo - Passo 11 (Valida se o aluno esta vinculado a disciplina)**

1. Usuário seleciona o alunos porém ele não está vinculado a disciplina
2. O sistema exibe uma mensagem "O aluno não está vinculado a disciplina selecionada"
3. O sistema não efetua a seleção do aluno

**Fluxo Alternativo - Passo 16 (Valida as avaliações cadastrados para a disciplina)**

1. Usuário seleciona as avaliações cadastrados para a disciplina
2. O sistema exibe uma mensagem "Não existem avaliações cadastrados para a disciplina selecionada"
3. O sistema permite que a avaliação seja cadastrado
4. O sistema não permite que insira a nota caso a avaliação não esteja cadastrado.

**Fluxo Alternativo - Passo 18 (Valida se a data de digitação é permitida)**

1. Usuário seleciona uma avaliação cadastrado porém a data não está dentro do prazo estipulado
2. O sistema exibe uma mensagem "A data de digitação para a nota já expirou solicite a liberação ao departamento"
3. O sistema não efetua a seleção da avaliação
4. O sistema não habilita a opção de digitação da nota
5. O sistema apresenta tela de solicitação de liberação para o departamento

**Fluxo Alternativo - Passo 21 (Valida se a nota digitada não é nula)**

1. Usuário não digita a nota e confirma
2. O sistema exibe uma mensagem "A nota é inválida por favor digite uma nota entre 0 e 10"
3. O sistema não efetua a confirmação da digitação da nota

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**
1. [TURMA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
2. [DISCIPLINA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)
3. [ALUNO](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. DATA
4. FUNCIONÁRIO
5. BIMESTRE
6. ATIVIDADE
7. NOTA
8. OBSERVAÇÃO

### REGRAS DE NEGÓCIO
**(RN1)** Valida se o aluno esta vinculado a turma
 - Sistema deve consultar o vinculo do aluno com turma
 - Se o aluno não estiver vinculado a turma o sistema deve informar e solicitar a enturmação.
[Enturmar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)


**(RN2)** Valida se o aluno esta vinculado a disciplina
 - Sistema deve consultar o vinculo do aluno com turma
 - Se o aluno não estiver vinculado a disciplina o sistema deve informar e solicitar o cadastro da disciplina.
[Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)

**(RN3)** Valida as avaliações cadastrados para a disciplina
- Sistema não deve permitir a digitação da nota caso não tenha avaliações cadastradas para a disciplina.

**(RN4)** Valida se a data de digitação é permitida
- Sistema não deve permitir a digitação da nota caso o prazo de digitação esteja expirado. 

**(RN5)** Valida se a nota digitada não é nula
- Sistema não deve permitir a confirmação da nota digitada se o campo estiver em branco.
