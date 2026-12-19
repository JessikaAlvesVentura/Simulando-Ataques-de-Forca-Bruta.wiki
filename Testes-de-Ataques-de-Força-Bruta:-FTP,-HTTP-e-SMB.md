O intuito dessas simulações é mostrar, de forma simples, como é possível realizar ataques de invasão e/ou vazamento de logins e senhas, utilizando wordlists criadas ou usando listas vazadas de senhas comuns mais utilizadas.

Antes de iniciar os testes de ataques, instalamos o metasploitable e o kali linux e realizamos as configurações necessárias para seguir com o intuito do aprendizado. No metasploitable, foi possível verificar o IP que cada aluno usaria. E, através do kali linux, utilizamos a ferramenta Medusa para seguir com os testes.

Antes de iniciar, foi necessário criar arquivos .txt para que pudéssemos usar na simulação, arquivos estes contendo logins e senhas simples e fáceis.

Para o FTP e HTTP foram criados os arquivos 'users.txt' e 'pass.txt'
E para o SMB os arquivos 'enum4_output.txt', 'smb_users.txt' e 'senhas_spray.txt', conforme mostrado no ls do print abaixo:

<img width="675" height="99" alt="Arquivos_txt_criados" src="https://github.com/user-attachments/assets/7831749f-fe26-41d3-92f9-7a816064efa8" />

Após a criação dos arquivos, foi realizados testes:

FTP:

<img width="877" height="477" alt="Ataque_FTP_Success" src="https://github.com/user-attachments/assets/8fda09e6-e987-4be3-ac71-883995c0e81e" />

Validação da simulação FTP:

<img width="327" height="184" alt="Validacao_ataque_FTP" src="https://github.com/user-attachments/assets/14680deb-87c4-43b1-ac82-295163cb4027" />

HTTP:

<img width="963" height="552" alt="Ataque_HTTP_Success" src="https://github.com/user-attachments/assets/db2bc56a-9ae8-48b5-982e-856f84684607" />

SMB:

<img width="956" height="494" alt="Ataque_SMB_Success" src="https://github.com/user-attachments/assets/048c4ad1-1e7c-4104-a9b7-c89c26baa09a" />

Validação da simulação do SMB:

<img width="744" height="373" alt="Validacao_ataque_SMB" src="https://github.com/user-attachments/assets/a55a9963-5873-4859-a2bc-2016190f5d12" />


Com os testes de ataques feitos, aprendemos que é simples e fácil descobrir logins e senhas se as mesmas não forem fortes/indecifráveis o suficiente e aprendemos a importância de ter múltiplos fatores de validação para não termos dados vazados e/ou termos nossas contas invadidas.