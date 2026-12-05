# agente-saude-uige
Saúde Uíge: agente de informação sobre malária e cólera

Projecto da cadeira de Inteligência Artificial I, 3.º ano de Engenharia Informática, Instituto Politécnico da Universidade Kimpa Vita (UNIKIVI). Docente: Nkanga Pedro, MSc.

Aplicação online: https://levi5230.github.io/agente-saude-uige/

Aviso de saúde. Esta página é um projecto académico. Não é do Ministério da Saúde nem da Organização Mundial da Saúde. A informação é educativa e não substitui consulta, diagnóstico nem tratamento. Com febre, diarreia intensa, vómitos persistentes ou sinais de perigo, vá de imediato à unidade de saúde mais próxima.

O problema

No Uíge, a malária e a cólera continuam a ser problemas de saúde frequentes. Muitas pessoas procuram a unidade de saúde tarde ou cometem erros em casa que agravam a doença. Este projecto propõe um agente de IA, acessível por uma página web no telemóvel, que responde em linguagem simples sobre prevenção, sinais de alerta e quando ir à unidade de saúde.

O que o agente faz e o que nunca faz

Faz:

	•	Responde sobre malária, cólera e saneamento básico (água segura, latrina, lavar as mãos).
	•	Responde com base numa base de conhecimento com fontes, e indica a fonte.
	•	Manda de imediato para a unidade de saúde quando a pergunta descreve sinais de perigo.
	•	Diz que não sabe quando a informação não existe.

Nunca faz:

	•	Diagnosticar ("tem malária" ou "tem cólera").
	•	Indicar medicamentos, doses ou receitas.
	•	Responder a assuntos fora de malária, cólera e saneamento.

Como funciona

	1.	A pessoa escreve a pergunta no chat da página.
	2.	A página envia a pergunta ao agente, criado na plataforma n8n.
	3.	Se há sinais de perigo ou pedido de medicamento, o agente responde com uma mensagem fixa de encaminhamento, antes de qualquer modelo de IA.
	4.	Nos outros casos, o agente procura na base de conhecimento os trechos relevantes e responde com a fonte e o aviso de saúde.
	5.	A página bloqueia respostas que contenham doses ou nomes de medicamentos
	
	 ##MEMBROS DA EQUIPA E FUNÇÃO 
  1-Levi Manuel Alberto—->Configuração do Agente no N8N
  2-Ramos Brito Fernando—->Testes com Utilizadores 
  3-Gonçalves Pinto Domingos—-> Coordenação e Relatório 
  4-Matondo Alberto Maurício Desenvolvimento da Página Web
  5-Elisa Miguel Adolfo—-> Contato co
  os profissionais de saúde( na recolha de dados)

