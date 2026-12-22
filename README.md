# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Desafio de projeto do Bootcamp AWS - Cibersegurança (DIO), módulo Pentest e Hacking Ético.

## Escopo e ética

Este repositório documenta uma **simulação em laboratório isolado**, conforme o desafio da DIO. Nenhum sistema de terceiros foi atacado. Os cenários abaixo só devem ser reproduzidos em máquinas virtuais próprias e vulneráveis por desenho (Metasploitable 2 e DVWA), em rede interna host-only, sem exposição à internet e com autorização sobre o ambiente.

## Objetivo

Compreender como ataques de força bruta funcionam em serviços diferentes (FTP, formulário web e SMB), como o Medusa automatiza tentativas de login, e quais controles reduzem esse risco.

## Ambiente de laboratório (desenho)

- VirtualBox com duas VMs: Kali Linux (auditoria) e Metasploitable 2 (alvo vulnerável).
- Rede interna host-only entre as VMs, por exemplo 192.168.56.0/24, sem rota para a rede doméstica ou para a internet.
- DVWA acessível apenas a partir da VM Kali, dentro da rede interna.
- Snapshots das VMs antes dos testes, para restaurar o estado.
- Descoberta do alvo na rede interna com varredura limitada ao laboratório, por exemplo: `nmap -sV 192.168.56.0/24`.

## Conceitos estudados nas aulas

- **Brute force clássico**: testar muitas senhas contra uma conta; ruidoso e fácil de bloquear com rate limiting.
- **Password spraying**: poucas senhas prováveis contra muitas contas, para reduzir bloqueios por conta.
- **Credential stuffing**: reutilizar pares usuário/senha vazados em outros serviços; mitigado por senhas únicas e MFA.
- Ferramentas relacionadas apresentadas: Hydra, Ncrack, John the Ripper (hashes offline), WPScan (WordPress), Patator e Medusa.
- Wordlists: listas pequenas e fictícias de usuários e senhas comuns criadas para o laboratório, em vez de listas reais de vazamentos.

## Wordlists de laboratório (fictícias)

`usuarios.txt` (exemplo):

```text
admin_lab
usuario_teste
operador_lab
```

`senhas.txt` (exemplo, senhas fracas de laboratório):

```text
senha123
lab2026
trocar123
```

## Cenários simulados documentados

Os comandos abaixo são exemplos de estudo para o laboratório isolado descrito acima, usando o IP fictício do alvo interno `192.168.56.101`.

### 1. FTP no Metasploitable 2

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp
```

Validação esperada: o Medusa indica sucesso apenas quando a credencial de laboratório é aceita pelo serviço FTP da VM vulnerável. Em ambiente real, FTP sem TLS expõe credenciais em texto claro; a mitigação é migrar para SFTP/FTPS, desativar FTP anônimo e aplicar bloqueio após tentativas.

### 2. Formulário web (DVWA)

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M http -m DIR:/dvwa -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m "FAIL=Login failed"
```

Ajustes de formulário variam conforme a página de login do laboratório. Lições: CAPTCHA, rate limiting, bloqueio progressivo, MFA e mensagens de erro genéricas reduzem a automação.

### 3. SMB: enumeração e password spraying

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M smbnt
smbclient -L //192.168.56.101 -U usuario_teste
```

A enumeração de usuários e compartilhamentos em SMB mal configurado amplia o impacto: com uma credencial fraca, é possível listar recursos e tentar acesso a pastas. Mitigações: SMB assinado, desativar SMBv1, senhas fortes e únicas, MFA onde aplicável, segmentação de rede e menor privilégio nos compartilhamentos.

## Resultados e interpretação (simulação)

- Serviços legados e senhas fracas permitem sucesso rápido mesmo com wordlists pequenas.
- Password spraying é mais discreto que brute force concentrado, por isso a detecção deve olhar o conjunto de falhas por origem e por serviço, não só por conta.
- A validação de acesso (por exemplo, listar compartilhamentos com smbclient no laboratório) mostra impacto real além do login.
- Logs de autenticação repetida, origens incomuns e horários atípicos são sinais para alerta em SIEM/CloudTrail/GuardDuty em ambientes em nuvem.

## Medidas de prevenção

1. Senhas longas, únicas e gerenciadas; proibição de senhas comuns.
2. MFA para acessos remotos, administrativos e aplicações web.
3. Rate limiting, bloqueio progressivo e CAPTCHA em formulários de login.
4. Desativar protocolos inseguros (FTP, Telnet, SMBv1) e usar alternativas cifradas.
5. Segmentação de rede e exposição mínima de serviços.
6. Monitoramento e alertas de falhas de autenticação e password spraying.
7. Atualizações e hardening de serviços; revisão periódica de contas e compartilhamentos.

## Limitações do Medusa

- Depende de módulos por serviço e de parâmetros corretos de formulário.
- Não substitui análise manual, nem contorna MFA, CAPTCHA ou bloqueios bem configurados.
- Gera ruído detectável; em auditoria autorizada, limites de taxa e janela de teste devem ser combinados antes.

## Conclusão

O projeto demonstra, em ambiente controlado e documentado, por que credenciais fracas e serviços expostos são uma combinação crítica, e como controles simples de autenticação, rede e monitoramento reduzem drasticamente a eficácia de ataques de força bruta.
