# Desafio de projeto DIO

> Todo o laboratório tem fins exclusivamente educacionais. Os testes foram feitos apenas em máquinas virtuais próprias e isoladas. Essas técnicas nunca devem ser usadas em sistemas ou redes de terceiros sem autorização prévia.

Nesse projeto vamos realizar testes de força bruta(brute force) utilizando a ferramenta Medusa, no Kali Linux que será nosso sistema operacional de auditoria, e o Metasploitable 2 que será a máquina alvo.

## Configuração do Ambiente

- O primeiro passo é baixar e configurar nossa máquina virtual pelo virtualbox. Vamos utilizar o VirtualBox para instalar o Kali Linux e o Metasploitable 2.
- Para o nosso laboratório (ambiente controlado), tanto o Kali Linux quanto o Metasploitable 2 precisam estar com a rede configurada como Rede Exclusiva de Hospedeiro (Host-Only) permitindo a comunicação entre as duas máquinas de uma rede isolada.
- Antes de começar os testes, precisamos criar um snapshot no Metasploitable 2 para garantir que, caso alguma alteração seja realizada durante o laboratório, seja possível restaurar a máquina ao estado anterior.
- Após realizar o login nas duas máquinas, devemos executar um teste de conectividade a partir do Kali Linux, utilizando o comando `ping -c 3 endereço_IP_do_Metasploitable`, para verificar se a comunicação entre as máquinas está funcionando.

## Brute Force com Medusa no FTP

- É necessário executar o comando `ip a` no Metasploitable 2 que é nossa máquina alvo, para identificar seu endereço de IP.
- No Kali Linux, devemos executar o comando `nmap -sV -p 21,22,80,445,139 endereço_IP_do_Metasploitable`, que realiza uma varredura nas portas especificadas, identificando os serviços e suas versões.
- O comando `ftp endereço_IP_do_Metasploitable`, inicia uma conexão com o serviço FTP do servidor informado, permitindo acessar o serviço de transferência de arquivos.
- Ao tentar estabelecer a conexão com o Metasploitable 2, será solicitado um nome de usuário (login) e uma senha para autenticação. Nesse cenário, vamos estudar como a ferramenta Medusa é utilizada em auditorias controladas para avaliar a resistência da autenticação FTP.
- Precisamos criar wordlists de teste, que são arquivos contendo possíveis nomes de usuários e senhas. Para isso vamos utilizar os comandos: `echo -e "user\nmsfadmin\nadmin\nroot" > users.txt` para (usuários) e `echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt` para (senhas)
- A ferramenta Medusa permite realizar testes automatizados de autenticação, O comando `medusa -h endereço_IP_do_Metasploitable -U users.txt -P pass.txt -M ftp -t 6` executa a ferramenta Medusa para testar a autenticação do serviço FTP no endereço IP informado, utilizando as listas de usuários (-U users.txt) e senhas (-P pass.txt), o módulo FTP (-M ftp) e seis tarefas paralelas (-t 6).
- Após a etapa de auditoria, utilizamos as credenciais encontradas para realizar a autenticação no serviço FTP. Executamos o comando `ftp endereço_IP_do_Metasploitable`, informamos o usuário e a senha e verificamos se a conexão com o Metasploitable 2 foi estabelecida com sucesso.

## Brute Force com Medusa no DVWA

- É necessário executar o comando `ip a` no Metasploitable 2 que é nossa máquina alvo, para identificar seu endereço de IP.
- Através do navegador vamos acessar `endereço_IP_do_Metasploitable/dvwa/login.php` que corresponde a página de login do DVWA (Damn Vulnerable Web Application) no servidor Metasploitable. O IP identifica o servidor, /dvwa indica o diretório da aplicação e /login.php corresponde à página de autenticação.
- Na página de login, podemos realizar uma tentativa de autenticação com credenciais de teste.
- Pressionar Fn + F12 para acessar as ferramentas de desenvolvedor do navegador (DevTools), que permite inspecionar elementos, analisar HTML, CSS e requisições da página.
- Clicar na aba network que permite visualizar e analisar as requisições e respostas HTTP/HTTPS realizadas pelo navegador durante o acesso ao site.
- No Kali Linux, devemos executar o comando `echo -e "user\nmsfadmin\nadmin\nroot" > users.txt` e `echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt` para criar as wordlists de teste, 
- com as wordlist criadas vamos utilizar a ferramenta Medusa com o comando:
`medusa -h endereço_IP_do_Metasploitable -U users.txt -P pass.txt -M http \
  -m PAGE '/dvwa/login.php' \
  -m FORM: 'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6` que informa o endereço do servidor (-h), o arquivo de usuários (-U), o arquivo de senhas (-P) e o módulo HTTP (-M). 
-m PAGE = Parâmetro relacionado ao caminho da página de autenticação. | -m FORM  = Parâmetro relacionado aos campos e dados do formulário de login.  | ^USER^ e ^PASS^ = Marcadores 
que representam os campos de usuário e senha. | -m FAIL = Define um indicador de falha de autenticação, neste exemplo, a mensagem "Login failed". | -t 6 = Define a quantidade
 de tarefas simultâneas (threads).
- Após a análise dos resultados da auditoria, podemos verificar a autenticação no DVWA utilizando credenciais autorizadas do laboratório, diretamente pela página de login do DVWA 
- No Kali Linux o comando `medusa -M http -q` consulta informações de ajuda e opções disponíveis no módulo HTTP da ferramenta Medusa.

## Enumeração de Usuários e Password Spraying no SMB

- É necessário executar o comando `ip a` no Metasploitable 2 que é nossa máquina alvo, para identificar seu endereço de IP.
- No Kali Linux, podemos executar o comando `enum4linux -a endereço_IP_do_Metasploitable | tee enum4_output.txt` que executa a enumeração de informações do servidor SMB no IP informado. O parâmetro -a solicita uma coleta ampla 
de informações, | direciona a saída para o comando tee e tee exibe o resultado no terminal e salva uma cópia no arquivo enum4_output.txt;
- O comando `less enum4_output.txt` permite abrir o arquivo gerado para visualizar sem modificar seu conteúdo no terminal, 
- Podemos criar wordlists de teste utilizando os comandos `echo -e "user\nmsfadmin\nservice" > smb.users.txt` para a lista de usuários e `echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt` para a lista de senhas. 
- O Password Spraying consiste em testar uma mesma senha em diferentes contas, em vez de testar várias senhas para um único usuário. Essa técnica pode passar despercebida por mecanismos que monitoram apenas várias tentativas em uma mesma conta. 
- A ferramenta Medusa possui o módulo SMBNT, utilizado para avaliar a autenticação no serviço SMB. Seus parâmetros permitem identificar o servidor, os arquivos de usuários e senhas e os limites de tarefas simultâneas. Devemos utilizar o comando `medusa -h endereço_IP_do_Metasploitable -U smb.users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50`
o -h indica o endereço IP, -U referencia o arquivo de usuários, -P referencia o arquivo de senhas, -M seleciona o módulo SMBNT, -t define a quantidade de tarefas simultâneas por 
host e -T define o limite de tarefas simultâneas no total.
- O comando `smbclient -L //endereço_IP_do_Metasploitable -U msfadmin`  utiliza o cliente SMB para consultar os compartilhamentos disponíveis no servidor informado. O parâmetro -L lista os compartilhamentos e -U informa o usuário utilizado na autenticação.

## Recomendações de Mitigação

Os testes demonstram como senhas fracas e mecanismos de autenticação sem proteção adequada podem representar riscos para os serviços de rede, algumas medidas de prevenção são: 
- Utilizar autenticação multifator (MFA), sempre que possível; 
- Usar senhas fortes e exclusivas;
- Realizar o bloqueio de IPs após múltiplas tentativas de login;
- Adotar o monitoramento inteligente de logs e comportamento dos acessos;
- Realizar auditorias regulares para identificar falhas nos mecanismos de autenticação.
