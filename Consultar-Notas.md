### NOME
Consultar notas

### DESCRIÇÃO
Consultar as Notas do Aluno

### ATORES
1. Professor
2. Aluno

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Aluno)
2. [Cadastrar Turma](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. [Enturmar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)
4. [Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)
5. [Cadastrar Professor](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Professor)
6. [Notas Trabalho](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Notas-Trabalhos)
7. [Notas Avaliação](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Nota-Avalia%C3%A7%C3%B5es)

### FLUXO PRINCIPAL
1. Aluno acessa o sistema com o seu login e senha
2. Sistema valida RN1 - Validar dados do aluno
3. Sistema exibe as opções 
4. Aluno escolhe a opção _"Consultar notas"_
5. Sistema exibe uma tela de filtragem
6. Aluno escolhe o ano letivo
7. Sistema exibe as disciplinas do curso 
8. Aluno escolhe a disciplina que deseja saber a nota
9. Sistema mostra a média do aluno naquela disciplina
10. Sistema valida a aprovação do aluno RN2 - Situação do aluno
11. Aluno clica na disciplina e escolhe a opção que deseja: _"Notas dos Trabalhos"_ ou _"Notas Avaliações"
12. Sistema redimensiona para a página que o aluno escolher para o detalhamento da nota
13. Aluno aperta o botão _"Sair"_

> ### FLUXOS ALTERNATIVOS
**(A1) Aluno não ter nota lançada**
- **1.1** Aluno seleciona a disciplina, mas não aparece a nota
- **1.2** Sistema exibe a mensagem _"Notas ainda não lançadas, consultar professor!"_

> ### ESTRUTURA DE DADOS
**(ED1) Boletim do Aluno**
- **1.1** [Turma](Cadastrar_Turma)
- **1.1** [Aluno](Cadastrar_Aluno)
- **1.1** Data
- **1.1** Bimestre
- **1.1** Tipo Avaliação
- **1.1** Nota
- **1.1** Frequência
- **1.1** Situação do Aluno: Aprovado ou Reprovado

> ### REGRAS DE NEGÓCIO
**(RN1)** Validar dados do aluno
- Sistema valida se os dados preenchidos são de um aluno cadastrado 

**(RN2)** Validar situação do aluno
- Sistema valida se a média das notas for >= 7.0, o aluno esta _"Aprovado"_
- Sistema valida se a média das notas for < 7.0, o aluno esta _"Em exame"_
