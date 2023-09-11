## Como descobrir quais GPOs estão sendo aplicadas a uma conta de usuário/computador

* GPRESULT /R
(Para informações resumidas)

 
* GPRESULT /V
(Para informações detalhadas)


* GPRESULT /H Report.html
(Para exportar o relatório para um arquivo html)

Obs: Para exibir as diretivas aplicadas a nível de computador basta executar o prompt de comando com privilégios administrativos (Botão direito “Executar como administrador”)


Cursos preparatórios para Certificações Microsoft

Conheça meus cursos preparatórios para Certificações Microsoft e esteja apto para ser aprovado em apenas 4 Semanas.

Clique AQUI e saiba mais.

 
* GPRESULT /S
(Especifica o sistema remoto com o qual será estabelecida a conexão)

 

* GPRESULT /U [domínio\]usuário
(Especifica o contexto de usuário sob o qual o comando deve ser executado)

 

* GPRESULT /P [senha]
(Especifica a senha do contexto de usuário fornecido. Solicita uma entrada, se omitido).

 

* GPRESULT /SCOPE
(Especifica se o usuário ou as configurações do computador precisam ser exibidas)

 

* GPRESULT /USER   [domínio\] usuário
(Especifica o nome de usuário para o qual os dados RSOP devem ser exibidos)

 

* GPRESULT /X    <nome de arquivo>
(Salva o relatório em formato XML no local e com o nome de arquivo especificado pelo parâmetro <nome de arquivo>)

 

* GPRESULT /H    <nome de arquivo>
(Salva o relatório em formato HTML no local e com o nome de arquivo especificado pelo parâmetro <nome de arquivo>)

 

* GPRESULT /F
(Força gpresult a substituir o nome de arquivo especificado no comando /X ou /H)

 

* GPRESULT /R
(Exibe dados resumidos de RSoP)

 

* GPRESULT /V
(Especifica a exibição de informações detalhadas. As informações detalhadas fornecem configurações adicionais detalhadas que foram aplicadas com precedência 1)

 

* GPRESULT /Z
(Especifica que as informações superdetalhadas devem ser exibidas. As informações superdetalhadas fornecem configurações adicionais detalhadas que foram aplicadas com precedência 1 e superior. Isso permite ver se uma configuração foi definida em diversos locais)

 

* GPRESULT /?
(Exibe esta mensagem de ajuda).

 
Outros Exemplos:
  GPRESULT /R

  GPRESULT /H GPReport.html

  GPRESULT /USER nome_usuário_destino /V

  GPRESULT /S sistema /USER nome_usuário_destino /SCOPE COMPUTER /Z

  GPRESULT /S sistema /U nome_usuário /P senha /SCOPE USER /V

* TaskManager [taskmgr]
* Privilege Elevation [runas /user:nomeusuario@dominio[.]com[.]br cmd]
* Active Directory [dsa.msc]
* Painel de Controle [control panel]
* Salvar o resultado CMD em .txt [netstat -na > neststat.txt]
