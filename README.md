# Auditoria de autenticação com Kali Linux, Medusa e Metasploitable 2

## 1. Sobre o projeto

Este projeto documenta um laboratório de segurança ofensiva montado no VirtualBox, com o **Kali Linux** como máquina de auditoria e o **Metasploitable 2** como alvo vulnerável. O objetivo foi reconhecer os serviços expostos, criar pequenas listas de usuários e senhas e observar como tentativas automatizadas de autenticação podem encontrar credenciais fracas.

A ferramenta principal foi o **Medusa**, utilizada nos testes dos serviços FTP, HTTP e SMB. Também foram utilizados o **Nmap** para reconhecimento de portas e serviços, o **enum4linux** para enumeração de informações SMB/NetBIOS e o **smbclient** para verificar os compartilhamentos.

## 2. Escopo e topologia do laboratório

| Máquina | Função | Endereço observado |
|---|---|---|
| Kali Linux | Atacante / estação de auditoria | `192.168.56.102/24` |
| Metasploitable 2 | Máquina-alvo vulnerável | `192.168.56.101/24` |

### Ferramentas observadas

- **VirtualBox:** execução das duas máquinas virtuais.
- **Kali Linux:** sistema utilizado para os testes.
- **Metasploitable 2:** alvo deliberadamente vulnerável.
- **Nmap:** identificação de portas e versões de serviços.
- **Medusa 2.3:** automação de tentativas de autenticação.
- **enum4linux:** enumeração de informações SMB/NetBIOS.
- **smbclient:** consulta aos compartilhamentos SMB.
- **DVWA:** aplicação web vulnerável acessada pelo navegador.

## 3. Preparação do ambiente

### 3.1. Configurar as máquinas virtuais

1. Criar ou importar uma VM com Kali Linux.
2. Criar ou importar uma VM com Metasploitable 2.
3. No VirtualBox, configurar as interfaces de rede das duas VMs para a mesma rede isolada. Para este desafio, a opção indicada é **Adaptador somente-anfitrião (Host-only)**.
4. Iniciar as duas VMs e abrir um terminal em cada uma.
5. Confirmar que os endereços de rede pertencem à mesma sub-rede.

### 3.2. Identificar os endereços IP

No Kali, a captura mostra a consulta às interfaces com:

```bash
ip -br -c a
```

O endereço observado na interface de rede foi `192.168.56.102/24`.

No Metasploitable 2, foi consultada a configuração de rede com:

```bash
ip a
```

A interface `eth0` apresentou o endereço `192.168.56.101/24`.

> Os nomes e endereços de interface podem mudar conforme a configuração do VirtualBox.

### 3.3. Testar a conectividade

No Kali, foi realizado um teste de comunicação com o alvo:

```bash
ping 192.168.56.101
```

A captura mostra respostas ICMP do endereço `192.168.56.101` e estatística final sem perda de pacotes. Isso indica que as VMs conseguiam se comunicar pela rede configurada.

![Kali e Metasploitable 2 com os endereços IP e o teste de conectividade](images/01-ambiente-e-conectividade.png)

## 4. Reconhecimento de portas e serviços com Nmap

Antes de iniciar os testes de autenticação, foi feita uma identificação dos serviços disponíveis no alvo.

```bash
nmap -n -Pn -sV -p 21,22,80,445,139 192.168.56.101
```

- `nmap`: inicia a ferramenta de reconhecimento.
- `-sV`: solicita a identificação das versões dos serviços detectados.
- `-p`: limita a verificação às portas informadas.
- `-n`: não tenta resolver DNS.
- `-Pn`: pula a descoberta inicial do host.
- `192.168.56.101`: endereço do Metasploitable 2.

### 4.1. Resultado observado

| Porta | Serviço | Identificação exibida pelo Nmap |
|---|---|---|
| `21/tcp` | FTP | `vsftpd 2.3.4` |
| `22/tcp` | SSH | `OpenSSH 4.7p1` (Debian/Ubuntu, protocolo 2.0) |
| `80/tcp` | HTTP | `Apache httpd 2.2.8` (Ubuntu, DAV/2) |
| `139/tcp` | NetBIOS/SMB | Samba `smbd 3.X - 4.X`, grupo `WORKGROUP` |
| `445/tcp` | SMB | Samba `smbd 3.X - 4.X`, grupo `WORKGROUP` |

A identificação das portas ajudou a selecionar os cenários de teste: FTP na porta 21, aplicação web na porta 80 e SMB nas portas 139 e 445.

![Reconhecimento de serviços com Nmap](images/02-reconhecimento-nmap.png)

A captura seguinte mostra também uma verificação direcionada das portas relevantes e o início da conexão FTP:

![Verificação direcionada e conexão com o serviço FTP](images/04-scan-direcionado-e-conexao-ftp.png)

## 5. Teste de autenticação no FTP com Medusa

### 5.1. Criar listas de usuários e senhas

No Kali, foram criados dois arquivos pequenos para simular uma wordlist.

**`users.txt`**

```text
user
msfadmin
admin
root
```

**`pass.txt`**

```text
123456
password
qwerty
msfadmin
```

Os arquivos podem ser montados com os comandos abaixo:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt   

echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt 
```

A utilização de listas curtas facilita a observação do funcionamento da ferramenta. Em uma auditoria real, qualquer lista deve ser utilizada dentro do escopo autorizado e com controle sobre o volume de tentativas.

![Criação das listas users.txt e pass.txt](images/03-criacao-wordlists-ftp.png)

### 5.2. Executar o teste com Medusa

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Significado dos parâmetros:

- `-h 192.168.56.101`: define o host-alvo.
- `-U users.txt`: informa o arquivo com os nomes de usuários.
- `-P pass.txt`: informa o arquivo com as senhas candidatas.
- `-M ftp`: seleciona o módulo FTP do Medusa.
- `-t 6`: define a quantidade de tarefas paralelas indicada no comando.

A saída do Medusa registrou uma combinação válida para o serviço FTP, associada ao usuário `msfadmin` e à senha `msfadmin`.

![Execução do Medusa contra o serviço FTP](images/05-medusa-ftp.png)

### 5.3. Validar o acesso encontrado

Para verificar o resultado, foi aberta uma conexão FTP manualmente:

```bash
ftp 192.168.56.101
```

No prompt de autenticação, foi utilizado o usuário `msfadmin` e a senha identificada no teste. O servidor retornou:

```text
230 Login successful.
```

Essa resposta confirma que a autenticação FTP foi aceita pelo servidor. Portanto, o teste de FTP possui evidência de sucesso tanto na saída do Medusa quanto na validação manual.

![Validação manual do acesso FTP](images/06-validacao-ftp.png)

## 6. Tentativa de automação de login no DVWA (HTTP)

### 6.1. Acessar o formulário

No navegador do Kali, foi acessado o formulário de autenticação do DVWA:

```text
http://192.168.56.101/dvwa/login.php
```

A captura mostra os campos de usuário e senha e o botão de login. As ferramentas de desenvolvedor do navegador também estavam abertas na aba de rede, onde aparece uma requisição `POST` para `login.php`.

![Formulário de login do DVWA e painel de rede do navegador](images/07-dvwa-formulario-login.png)

### 6.2. Tentativa com Medusa

Foi feita uma tentativa de utilizar o módulo HTTP do Medusa com os arquivos de usuários e senhas. A linha de comando registrada nas capturas contém os parâmetros para a página, os campos do formulário e o texto de falha:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m FAIL='Login failed.' -t 6
```

**Atenção ao resultado:** a execução exibida apresentou avisos como `Invalid method: PAGE`, `Invalid method: FORM` e `Invalid method: FAIL=Login failed.`. Por isso, a configuração dos parâmetros do módulo HTTP não foi aceita corretamente pelo Medusa nessa tentativa.

Embora a saída também apresente mensagens de `ACCOUNT FOUND`, os avisos de método inválido impedem que esse resultado seja considerado uma validação confiável do formulário. Para o acesso ao formulário foi seguido o passo a passo da vídeo aula **Utilizando o Medusa para Simular Combinações de Acesso** do próprio conteúdo.

Assim, este cenário fica documentado como **tentativa realizada, porém inconclusiva**. Para concluir o teste corretamente, seria necessário conferir a sintaxe e os parâmetros aceitos pela versão do módulo HTTP instalado, além dos campos reais do formulário, do método HTTP, de possíveis cookies de sessão e de tokens de proteção utilizados pela aplicação.

![Tentativa HTTP com Medusa e avisos retornados](images/08-tentativa-medusa-http.png)

A captura abaixo mostra a interface inicial do DVWA aberta no navegador.

![Página inicial do DVWA](images/10-interface-dvwa.png)

## 7. Enumeração e teste de autenticação SMB

### 7.1. Enumerar informações com enum4linux

Para coletar informações do serviço SMB/NetBIOS, foi executado:

```bash
enum4linux -a 192.168.56.101 | tee enum_output.txt
```

- `enum4linux`: ferramenta de enumeração de informações relacionadas a SMB/NetBIOS.
- `-a`: solicita um conjunto amplo de verificações de enumeração.
- `tee enum_output.txt`: exibe a saída no terminal e grava uma cópia no arquivo `enum_output.txt`.

Entre as informações apresentadas nas capturas estão:

- Grupo de trabalho identificado como `WORKGROUP`.
- Nome NetBIOS associado ao alvo: `METASPLOITABLE`.
- Informações sobre serviços de compartilhamento e funções de rede.
- Indicação de que o servidor aceitava uma sessão com usuário e senha vazios em uma das verificações de sessão nula/anônima.

A aceitação de uma sessão sem credenciais é um achado relevante, pois pode permitir que um visitante obtenha informações sobre o serviço sem autenticação. O alcance real desse acesso deve ser avaliado separadamente, pois uma sessão nula não significa necessariamente que todos os arquivos ou compartilhamentos estejam acessíveis.

![Enumeração SMB com enum4linux](images/09-enumeracao-smb-enum4linux.png)

### 7.2. Preparar as listas para o teste SMB

Foram criados outros dois arquivos para simular uma wordlist.

**`smb_users.txt`**

```text
user
msfadmin
service
```

**`senhas_spray.txt`**

```text
123456
password
Welcome123
msfadmin
```

Os arquivos podem ser montados com os comandos abaixo:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt  

echo -e "n123456\password\nWelcome123\nmsfadmin" > senhas_spray.txt 
```

### 7.3. Executar o teste com Medusa

A execução mostrada utiliza o módulo SMB/NT:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

- `-h`: endereço do alvo.
- `-U`: arquivo de usuários candidatos.
- `-P`: arquivo de senhas candidatas.
- `-M smb`: módulo SMB do Medusa.
- `-t 2`: 	define a quantidade de tarefas simultâneas por host.
- `-T 50`: define a quantidade de hosts que podem ser processados simultaneamente.

A saída registra uma ocorrência de `ACCOUNT FOUND` com indicação de sucesso e acesso permitido para uma conta SMB. Essa mensagem é o resultado do teste automatizado apresentado na evidência.

**Observação sobre o conceito de password spraying:** o comando mostrado utiliza uma lista com vários usuários (`-U`) e um arquivo com várias senhas (`-P`). Isso testa combinações de usuários e senhas. No sentido mais estrito, *password spraying* consiste em testar uma senha comum contra vários usuários antes de passar à próxima senha, reduzindo a quantidade de tentativas concentradas em uma única conta.

![Criação das listas e execução do Medusa no SMB](images/11-wordlists-e-medusa-smb.png)

### 7.4. Validar a enumeração de compartilhamentos com smbclient

Depois da execução, foi utilizado o `smbclient` para consultar os compartilhamentos disponíveis com a conta `msfadmin`:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

O terminal solicitou a senha e apresentou uma lista de compartilhamentos, incluindo `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`. A listagem confirma que a consulta SMB conseguiu obter a relação de compartilhamentos nessa sessão.

![Consulta aos compartilhamentos com smbclient](images/12-validacao-smb.png)

## 8. Resumo dos resultados

| Cenário | Ferramentas | Resultado documentado | Situação |
|---|---|---|---|
| Reconhecimento | Nmap | Portas FTP, SSH, HTTP e SMB identificadas | Concluído |
| FTP | Medusa + cliente FTP | Credencial `msfadmin` identificada e login manual retornou `230 Login successful` | **Validado** |
| DVWA/HTTP | Navegador + Medusa | Formulário acessível; execução do Medusa apresentou avisos de método inválido | **Inconclusivo** |
| SMB | enum4linux + Medusa + smbclient | Informações de WORKGROUP/NetBIOS, compartilhamentos enumerados e mensagem de conta encontrada pelo Medusa | **Executado; evidências de acesso SMB** |

## 9. Recomendações de mitigação

Os testes demonstram por que serviços expostos e credenciais fracas precisam ser tratados como riscos de segurança. As medidas abaixo ajudam a reduzir esse tipo de exposição.

### FTP

- Evitar FTP tradicional quando possível, pois ele não protege as credenciais em trânsito.
- Preferir SFTP (sobre SSH) ou FTPS quando houver necessidade de transferência de arquivos.
- Remover contas padrão e trocar credenciais conhecidas ou reutilizadas.
- Restringir o acesso ao serviço por firewall e por faixa de IP autorizada.
- Registrar tentativas de login e monitorar padrões anormais de falha.

### Aplicações web e DVWA

- Não utilizar aplicações deliberadamente vulneráveis, como DVWA, em produção.
- Aplicar limitação de tentativas, atrasos progressivos e bloqueios temporários cuidadosamente planejados.
- Utilizar autenticação multifator sempre que possível.
- Implementar mensagens de erro que não revelem se o usuário ou a senha está incorreto.
- Proteger sessões, cookies e formulários; validar tokens CSRF quando aplicável.
- Manter o servidor web, a aplicação e suas dependências atualizados.
- Monitorar picos de falhas de autenticação e tentativas distribuídas entre várias contas.

### SMB

- Desabilitar sessões nulas/anônimas quando não forem necessárias.
- Restringir o acesso às portas 139 e 445 apenas às redes e máquinas que realmente precisam delas.
- Desabilitar SMBv1 e utilizar versões atuais e suportadas do protocolo.
- Revisar permissões de compartilhamentos, especialmente diretórios temporários ou graváveis.
- Aplicar o princípio do menor privilégio e remover contas padrão ou sem uso.
- Exigir senhas fortes e exclusivas; avaliar políticas de bloqueio e detecção sem permitir que elas próprias sejam usadas para negação de serviço.
- Monitorar enumeração de usuários, conexões anônimas e tentativas repetidas de autenticação.

### Controles gerais

- Usar senhas únicas e longas, preferencialmente gerenciadas por um gerenciador de senhas.
- Habilitar MFA em serviços críticos.
- Segmentar a rede e manter ambientes de teste separados dos sistemas de produção.
- Centralizar logs e criar alertas para padrões de autenticação suspeitos.
- Repetir auditorias após aplicar as correções para verificar se os riscos foram reduzidos.

## 10. Conclusão

O laboratório permitiu observar, de forma prática, como o reconhecimento de serviços orienta a escolha dos testes de autenticação. No FTP, a combinação fraca `msfadmin`/`msfadmin` foi encontrada e confirmada por uma conexão manual. No SMB, a enumeração revelou informações do grupo de trabalho, dados do serviço e compartilhamentos; a execução do Medusa também registrou uma conta com acesso permitido. Já no DVWA, a aplicação foi acessada e houve uma tentativa de automação, mas os avisos retornados pelo módulo HTTP indicam que a configuração precisa ser corrigida antes de considerar o teste concluído.

A principal lição é que senhas padrão ou previsíveis, serviços desnecessariamente expostos e permissões excessivas facilitam o trabalho de um atacante. A prevenção depende de uma combinação de credenciais fortes, controle de acesso, atualização dos serviços, monitoramento e segmentação de rede.

## 11. Estrutura do repositório

```text
lab-medusa-kali-metasploitable2/
├── README.md
└── images/
    ├── 01-ambiente-e-conectividade.png
    ├── 02-reconhecimento-nmap.png
    ├── 03-criacao-wordlists-ftp.png
    ├── 04-scan-direcionado-e-conexao-ftp.png
    ├── 05-medusa-ftp.png
    ├── 06-validacao-ftp.png
    ├── 07-dvwa-formulario-login.png
    ├── 08-tentativa-medusa-http.png
    ├── 09-enumeracao-smb-enum4linux.png
    ├── 10-interface-dvwa.png
    ├── 11-wordlists-e-medusa-smb.png
    └── 12-validacao-smb.png
```

## 12. Referências

- [Kali Linux — site oficial](https://www.kali.org/)
- [Medusa — documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Nmap — documentação oficial](https://nmap.org/book/)
- [GitHub — sintaxe básica de Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)