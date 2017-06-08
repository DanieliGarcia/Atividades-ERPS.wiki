### NOME
Consultar agenda de avaliações

### DESCRIÇÃO
Consultar o agendamento de avaliações cadastradas no sistema

### ATORES
1. Professor
2. Aluno

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Aluno)
2. [Cadastrar Turma](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. [Enturmar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)
4. [Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)
5. [Cadastrar Professor](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Professor)


### FLUXO PRINCIPAL
01. O aluno acessa o sistema com seu login e senha
02. Validar RN1 (Valida dados do Aluno)
03. O Usuário seleciona a disciplina que deseja visualizar a nota
04. Validar RN2 (Valida se o aluno esta vinculado a disciplina)
05. O sistema exibe uma tela com as notas separadas por bimestre
06. O sistema exibe em modo consulta do agendamento de avaliações
08. Validar RN3 (Valida se existem avaliações cadastradas para a disciplina)
09. O sistema exibe em tela o calendário do ano corrente para que o aluno possa selecionar o período da consulta
10. O Usuário confirma o período que deseja consultar
11. O sistema mostra em tela as avaliações agendadas para aquele período.
12. O sistema permite ao usuário que visualize os detalhes da avaliação. 
 
### FLUXOS ALTERNATIVOS
**Fluxo Alternativo - Passo 02 (Valida dados do Aluno)**

1. Usuário seleciona o login e senha
2. O sistema valida o cadastro do aluno caso os dados estejam incorretas o sistema exibe uma mensagem " Os dados estão incorretos, verifique o login e senha"
2. O sistema exibe uma mensagem "Ainda não está cadastrado, clique aqui e efetue seu cadastro"
3. O sistema não efetua o login do aluno

**Fluxo Alternativo - Passo 04 (Valida se o aluno esta vinculado a disciplina)**

1. Usuário seleciona o alunos porém ele não está vinculado a disciplina
2. O sistema exibe uma mensagem "O aluno não está vinculado a disciplina selecionada"
3. O sistema não efetua a seleção do aluno

**Fluxo Alternativo - Passo 08 (Valida se existem avaliações cadastradas para a disciplina)**

1. O sistema valida se existem avaliações agendadas no período informado, caso não haja
2. O sistema exibe uma mensagem "Não há avaliações cadastrada para o período selecionado"
3. O sistema não efetua a consulta do agendamento das avaliações

### ESTRUTURA DE DADOS
**CONSULTAR AGENDAMENTO DE AVALIAÇÕES**
1. [TURMA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
2. [DISCIPLINA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)
3. [ALUNO](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
4. BIMESTRE
5. PERÍODO
6. TIPO DA AVALIAÇÃO

### REGRAS DE NEGÓCIO
**(RN1)** Valida dados do Aluno
 - Sistema deve confirmar as informações de login e senha do aluno
 - Se o aluno não estiver cadastrado o sistema deve solicitar que o aluno efetue o cadastro.

**(RN2)** Valida se o aluno esta vinculado a disciplina
 - Sistema deve consultar o vinculo do aluno com turma
 - Se o aluno não estiver vinculado a disciplina o sistema deve informar e solicitar o cadastro da disciplina.
[Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)

**(RN3)** Valida se existem avaliações cadastradas para a disciplina
- Sistema verifica o período em que o usuário selecionou, se há avaliações agendadas para o período
