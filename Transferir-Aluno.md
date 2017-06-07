
## NOME
Transferir Aluno

### DESCRIÇÃO
Efetua a transferência do aluno entre turmas

### ATORES
1. Funcionário da Secretaria

### PRÉ CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Aluno)
2. [Cadastrar Turma](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. [Enturmar Aluno] (https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)

### FLUXO PRINCIPAL
01. Usuário acessa a tela de transferência de alunos
02. O sistema exibe o nome do aluno e a turma em que ele esta enturmado
03. Sistema mostra a seleção de turmas (apenas do ano letivo atual) para que o usuário possa escolher a turma para qual deseja transferir
04. Usuário seleciona turma desejada
05. Sistema vai exibir aluno já enturmados naquela turma (se houver)
06. Usuário seleciona consulta de alunos
07. Sistema exibe tela de consultas daquele curso
08. Usuário seleciona alunos a ser transferido e clica no botão transferir
09. Validar RN1 (Valida limite de alunos por turma)
10. Validar RN2 (Valida dependência da biblioteca)
11. Validar RN3 (Valida dependência financeira)
12. Validar RN4 (Valida a confirmação da transferência)
13. Após conferir se a transferência estiver correta, o usuário deverá escolher a opção confirmar.
14. Sistema fecha a tela de consulta
15. Sistema vai atualizar a tela de transferências.
16. Sistema atualiza o total de alunos matriculados

### FLUXOS ALTERNATIVOS
**Fluxo Alternativo - Passo 09 (Valida limite de alunos por turma)**

1. Usuário seleciona mais alunos que permite o cadastro da turma
2. O sistema exibe uma mensagem "Limite de aluno por turma ultrapassado"
3. O sistema não efetua a transferência.

**Fluxo Alternativo - Passo 10 (Valida dependência da biblioteca)**

1. Usuário seleciona um alunos que permite o cadastro da turma (VER)
2. O sistema exibe uma mensagem "Limite de aluno por turma ultrapassado"
3. O sistema não efetua a transferência.

**Fluxo Alternativo - Passo 11 (Valida dependência financeira)**

1. Usuário seleciona um alunos que permite o cadastro da turma (VER)
2. O sistema exibe uma mensagem "Limite de aluno por turma ultrapassado"
3. O sistema não efetua a transferência

**Fluxo Alternativo - Passo 12 (Valida a confirmação da transferência)**

1. Usuário seleciona um alunos que permite o cadastro da turma (VER)
2. O sistema exibe uma mensagem com os dados da transferência para que  usuário confirme se está de acordo.
3. O sistema não efetua a transferência

### ESTRUTURA DE DADOS
**TRANSFERIR ALUNO**
1. [Cadastrar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Aluno)
2. [Cadastrar Turma](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. [Enturmar Aluno] (https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)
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
**(RN4)** Valida dependência financeira
- Sistema deve solicitar confirmação sobre a transferência, caso as informações não estejam corretas. E reverter a transferência permitindo ao usuário que faça nova escolha.
