
## NOME
Notas Avaliação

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
08. Validar RN1 (Valida se o aluno esta vinculado a turma)
09. Sistema mostra as disciplinas cadastradas para a turma
10. O Usuário seleciona a disciplina que deseja inserir a nota
11. Validar RN2 (Valida se o aluno esta vinculado a disciplina)
12. O sistema exibe a opção para escolha do bimestre
13. O Usuário escolhe qual bimestre deseja inserir a nota
14. O Usuário digita qual a nota do aluno.
15. Validar RN3 (Valida se a nota digitada não é nula)
16. O sistema exibe uma tela de confirmação da nota digitada
17. O sistema exibe uma tela com opção para o usuário digitar uma observação adicional a nota.
18. O sistema fecha a tela de observações.
17. O usuário pode escolher entre confirmar a nota do aluno, editar a nota do aluno ou cancelar
18. O sistema exibe uma tela onde o usuário pode escolher digitar nova nota ou cancelar.
19. O Usuário seleciona a opção de digitar nova nota o sistema volta para a opção 13
20. O usuário escolhe a opção cancelar o sistema fecha a tela de digitação de notas.
21. Sistema vai atualizar a tela de Notas de Trabalhos


### FLUXOS ALTERNATIVOS
**Fluxo Alternativo - Passo 08 (Valida se o aluno esta vinculado a turma)**

1. Usuário seleciona o alunos porém ele não está vinculado a turma
2. O sistema exibe uma mensagem "O aluno não está vinculado a turma selecionada"
3. O sistema não efetua a seleção do aluno

**Fluxo Alternativo - Passo 11 (Valida se o aluno esta vinculado a disciplina)**

1. Usuário seleciona o alunos porém ele não está vinculado a disciplina
2. O sistema exibe uma mensagem "O aluno não está vinculado a disciplina selecionada"
3. O sistema não efetua a seleção do aluno

**Fluxo Alternativo - Passo 15 (Valida se a nota digitada não é nula)**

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

**(RN3)** Valida se a nota digitada não é nula
- Sistema não deve permitir a confirmação da nota digitada se o campo estiver em branco.