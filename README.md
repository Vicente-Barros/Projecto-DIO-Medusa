# Projecto-DIO-Medusa
Auditoria de segurança: Ataques de Força Bruta com Medusa e Kali Linux 
##Auditoria ao serviço FTP
##Objectivo
Realizar uma auditoria controlada ao serviço FTP do Metasploitable 2, utilizando a ferramenta Medusa, com o objectivo de avaliar a resistência das credenciais de autenticação.

##Ambiente utilizado
•	Máquina atacante: Kali Linux.
•	IP do atacante: 192.168.56.101.
•	Máquina de destino: Metasploitable 2.
•	IP do destino: 192.168.56.102.
•	Serviço testado: FTP.
•	Porta: 21.
•	Ferramenta: Medusa v2.3.

##Procedimento
Foi criada uma wordlist denominada ftp-lab.txt, contendo três palavras-passe destinadas exclusivamente ao ambiente de testes.
Posteriormente, foi executado o Medusa com o módulo FTP, indicando o endereço IP do equipamento de destino, o nome de utilizador e o ficheiro de palavras-passe.
##Resultado obtido
A ferramenta apresentou a mensagem ACCOUNT FOUND, indicando que identificou uma combinação válida de autenticação.
A combinação identificada foi:
•	Utilizador: msfadmin
•	Palavra-passe: msfadmin
•	Serviço: FTP
•	Estado: Autenticação bem-sucedida.

##Análise técnica
O teste demonstrou que uma palavra-passe simples e previsível pode ser identificada através de tentativas automatizadas utilizando uma wordlist.
A utilização de credenciais padrão representa um risco significativo para a segurança dos sistemas, especialmente quando os serviços estão acessíveis na rede.

##Recomendações de segurança
Recomenda-se:
1.	Substituir imediatamente as credenciais padrão.
Implementar palavras-passe fortes e exclusivas.
2.	Desactivar contas e serviços desnecessários.
3.	Restringir o acesso ao serviço FTP.
4.	Monitorizar tentativas falhadas de autenticação.
5.	Preferir SFTP ou FTPS em substituição do FTP convencional, conforme as necessidades do ambiente.

##Conclusão do cenário
O primeiro cenário foi concluído com sucesso. A experiência permitiu compreender o funcionamento do Medusa, a utilização de wordlists e os riscos associados à utilização de credenciais fracas ou padrão.
