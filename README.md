# Simulando um Ataque de Brute Force com Medusa

Projeto prático desenvolvido para o desafio do bootcamp de Cybersecurity da DIO - Santander.

## Objetivo

Este projeto documenta a simulação de ataques de força bruta em diferentes serviços (FTP, HTTP, SMB) utilizando a ferramenta Medusa no Kali Linux contra um ambiente vulnerável (Metasploitable 2). O objetivo é demonstrar a compreensão da técnica, seu funcionamento e, mais importante, as medidas de mitigação para proteger os sistemas.

## Ferramentas e Ambiente

*   **Sistema Atacante:** Kali Linux
*   **Sistema Alvo:** Metasploitable 2
*   **Ferramenta de Ataque:** Medusa
*   **Virtualizador:** Oracle VirtualBox
*   **Configuração de Rede:** Host-Only (Rede Exclusiva de Hospedeiro)

---

## Cenário 1: Ataque de Força Bruta em FTP

Neste cenário, o objetivo foi obter acesso não autorizado a um servidor FTP (`vsftpd 2.3.4`) rodando na máquina alvo Metasploitable 2, que é conhecido por ter credenciais fracas.

### Passo 1: Reconhecimento

Primeiro, utilizamos o `nmap` para verificar se a porta 21 (FTP) estava aberta e para identificar a versão do serviço.

**Comando:**
```bash
nmap -sV -p 21 192.168.56.101
```

**Resultado:**
O `nmap` confirmou que a porta 21 estava aberta e rodando o serviço `vsftpd 2.3.4`.

### Passo 2: Ataque de Força Bruta com Medusa

Com a confirmação do serviço, utilizamos o `medusa` para executar um ataque de força bruta, testando uma lista de usuários e senhas comuns contra o serviço FTP.

**Comando:**
```bash
medusa -h 192.168.56.101 -U ~/wordlists/usuarios.txt -P ~/wordlists/senhas.txt -M ftp -f
```

**Resultado:**
O Medusa encontrou com sucesso as credenciais de acesso:
```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

`[INSERIR PRINT AQUI: Resultado do comando Medusa com a mensagem de SUCESSO]`

### Passo 3: Validação do Acesso

Para confirmar o sucesso, utilizamos as credenciais encontradas para logar no servidor FTP, o que resultou em um `Login successful`.

`[INSERIR PRINT AQUI: Tela de login do FTP com a mensagem "Login successful"]`

### Recomendações de Mitigação

Para se proteger contra ataques de força bruta em serviços FTP, recomenda-se:
*   **Senhas Fortes:** Implementar uma política de senhas robusta, exigindo complexidade e um comprimento mínimo.
*   **Account Lockout:** Configurar o bloqueio de contas após um número específico de tentativas de login falhas.
*   **Utilizar Fail2Ban:** Implementar ferramentas que monitoram logs e banem IPs com comportamento suspeito.
*   **Restringir Acesso:** Limitar o acesso ao FTP apenas a IPs confiáveis e usar protocolos seguros como SFTP ou FTPS.
*   **Manter Software Atualizado:** Garantir que todos os componentes do servidor estejam sempre na última versão.

---

## Cenário 2: Ataque de Força Bruta em Formulário Web (DVWA)

Neste cenário, o alvo foi o formulário de login da aplicação web vulnerável DVWA. O objetivo era demonstrar um ataque de força bruta contra um serviço HTTP.

### Passo 1: Preparação do Ambiente

Primeiro, acessamos o DVWA no endereço `http://192.168.56.101/dvwa` e fizemos login com as credenciais padrão (`admin`/`password`). Em seguida, na seção "DVWA Security", ajustamos o nível de segurança para **low**, garantindo que as vulnerabilidades estivessem expostas para o nosso teste.

### Passo 2: Investigação e Tentativas com Medusa

Esta fase se tornou um excelente exercício de troubleshooting, demonstrando como um profissional precisa adaptar suas ferramentas e estratégias.

**Tentativa 1: Módulo `web-form`**

Nossa primeira abordagem foi utilizar o módulo `web-form` do Medusa. Após inspecionar o formulário-alvo, montamos um comando, mas o Medusa retornou um erro `error code 302`. Diagnosticamos que a ferramenta não estava conseguindo lidar com o redirecionamento HTTP que o DVWA envia após uma tentativa de login.

**Tentativa 2: Módulo `http` (A Solução)**

Seguindo uma dica valiosa do vídeo de instrução do desafio, trocamos a estratégia. Utilizamos o módulo `http` genérico, que se provou mais eficaz. O alvo foi a página de login principal (`login.php`).

**Comando Final:**
```bash
medusa -h 192.168.56.101 -U ~/wordlists/usuarios.txt -P ~/wordlists/senhas.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login failed' -f
```

**Resultado:**
O comando funcionou, identificando a credencial correta para o DVWA:
```
ACCOUNT FOUND: [http] Host: 192.168.56.101 User: admin Password: password [SUCCESS]
```

`[INSERIR PRINT AQUI: Resultado do comando Medusa com a mensagem de SUCESSO para o DVWA]`

### Passo 3: Validação do Acesso

Para validar, usamos as credenciais `admin` e `password` na página de exercício de "Brute Force" e recebemos a mensagem de sucesso: "Welcome to the password protected area admin".

`[INSERIR PRINT AQUI: Tela do DVWA com a mensagem "Welcome..."]`

### Recomendações de Mitigação

Para se proteger contra ataques de força bruta em formulários web, recomenda-se:
*   **MFA (Multi-Factor Authentication):** A medida mais eficaz. Mesmo que um atacante descubra a senha, ele não poderá acessar a conta sem o segundo fator.
*   **CAPTCHA:** Implementar um CAPTCHA após algumas tentativas de login falhas para impedir que bots automatizem o ataque.
*   **Account Lockout:** Bloquear a conta do usuário após um número baixo de tentativas falhas (ex: 5 tentativas).
*   **Rate Limiting:** Limitar o número de tentativas de login que podem ser feitas a partir de um único endereço IP em um determinado período.
*   **Monitoramento e Alertas:** Criar alertas para notificar administradores sobre um número anormalmente alto de falhas de login.

---

## Cenário 3: Ataque de Password Spraying em SMB

Neste cenário final, demonstramos um ataque de *Password Spraying*. Diferente do brute force tradicional, esta técnica utiliza uma única senha (ou uma lista muito pequena) contra uma grande lista de usuários. É uma abordagem mais lenta e discreta, muito comum em ambientes corporativos.

### Passo 1: Reconhecimento e Enumeração de Usuários

Antes de atacar, o ideal é ter uma lista de usuários válidos. Usamos a ferramenta `enum4linux` para escanear o serviço SMB e extrair uma lista de nomes de usuário existentes no sistema alvo.

**Comando:**
```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```
A partir da saída deste comando, criamos uma lista de usuários (`smb_users.txt`) para o nosso ataque direcionado.

### Passo 2: Ataque com Medusa (Password Spraying)

Com a lista de usuários em mãos, o próximo passo foi "borrifar" uma pequena lista de senhas prováveis. Durante esta fase, o troubleshooting se mostrou crucial mais uma vez.

**Diagnóstico:**
A tentativa inicial de usar o módulo `-M smb` falhou com um erro de "módulo não encontrado". Descobrimos que o módulo correto a ser usado na instalação do nosso Medusa era o `-M smbnt`.

**Comando Final:**
```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -f
```

**Resultado:**
O Medusa, usando o módulo correto, encontrou com sucesso uma credencial com privilégios administrativos.
```
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

`[INSERIR PRINT AQUI: Resultado do comando Medusa com a mensagem de SUCESSO para o SMB]`

### Passo 3: Validação do Acesso

Para validar o acesso, usamos o `smbclient` para listar os compartilhamentos do servidor com a credencial encontrada, confirmando o acesso.

**Comando:**
```bash
smbclient -L //192.168.56.101 -U msfadmin
```

`[INSERIR PRINT AQUI: Saída do smbclient listando os compartilhamentos]`

### Recomendações de Mitigação

Para se proteger contra ataques de força bruta e password spraying em SMB:
*   **Políticas de Senha Fortes:** Exigir senhas longas, complexas e com rotação periódica.
*   **Account Lockout:** Implementar políticas de bloqueio de conta após poucas tentativas falhas. Isso é especialmente eficaz contra brute force tradicional.
*   **Monitoramento de Logs:** Monitorar os logs de autenticação do SMB para detectar um grande número de falhas de login vindas de um mesmo IP (brute force) ou falhas de login para múltiplos usuários com a mesma senha (password spraying).
*   **Segmentação de Rede:** Restringir o acesso ao serviço SMB apenas para máquinas e segmentos de rede que absolutamente precisam dele. Evitar expor o SMB para a internet.
*   **Desativar Contas Inativas:** Regularmente desativar contas de usuários que não estão mais em uso.

---

## Conclusões e Recomendações Gerais de Mitigação

Este laboratório prático demonstrou a eficácia de ataques de força bruta e password spraying contra serviços comuns (FTP, HTTP, SMB) quando mal configurados ou protegidos por senhas fracas. A jornada através dos três cenários reforçou lições importantes:

1.  **Reconhecimento é Chave:** Ferramentas como `nmap` e `enum4linux` são cruciais para entender o alvo e aumentar drasticamente a eficiência de um ataque, permitindo a criação de listas de usuários direcionadas.

2.  **Ferramentas Têm Limitações:** O maior aprendizado foi a jornada de troubleshooting com o Medusa. Encontramos cenários (formulário web com redirect, módulo SMB ausente) onde a ferramenta não funcionou como esperado. Isso destaca a necessidade de um profissional de segurança não apenas saber usar uma ferramenta, mas saber diagnosticar seus problemas e, quando necessário, adaptar a estratégia ou substituí-la (como fizemos ao considerar o Hydra).

3.  **A Defesa é em Camadas:** Nenhum serviço está seguro apenas com senhas. A mitigação eficaz exige uma combinação de defesas: políticas de senhas fortes, autenticação multifator (MFA), bloqueio de contas, limitação de tentativas (rate limiting), monitoramento de logs e segmentação de rede. Cada recomendação de mitigação apresentada nos cenários contribui para uma postura de segurança mais robusta e resiliente.
