# projeto-bruteforce-dio

# Laboratório de Testes de Autenticação com Medusa e Kali Linux

Este repositório reúne um exercício prático de cibersegurança desenvolvido a partir de um desafio da Digital Innovation One (DIO). O trabalho tem como finalidade estudar vulnerabilidades relacionadas aos processos de autenticação, utilizando a ferramenta Medusa em um laboratório virtual controlado.

Foram explorados três cenários de estudo: autenticação FTP, formulário de acesso web por meio do DVWA e compartilhamentos SMB. Para os experimentos, foram utilizados Kali Linux, Metasploitable 2 e DVWA, todos configurados em uma rede virtual isolada.

## Aviso sobre utilização

Todo o material disponibilizado neste projeto possui finalidade educacional.

Os testes foram planejados para acontecer exclusivamente em máquinas virtuais próprias, conectadas por uma rede interna sem acesso à internet ou a sistemas externos.

Técnicas de auditoria de senhas e testes de autenticação somente devem ser realizadas mediante autorização expressa do responsável pelo ambiente. Sua utilização indevida pode gerar consequências legais e comprometer a segurança e a privacidade de terceiros.

## 1. Finalidade do laboratório

A proposta principal foi compreender como diferentes serviços podem apresentar fragilidades em seus mecanismos de autenticação.

Ao longo da atividade, foram abordados:

- Conceitos de força bruta e password spraying.
- Funcionamento da ferramenta Medusa.
- Identificação de serviços disponíveis em uma máquina de laboratório.
- Observação de falhas relacionadas ao uso de senhas fracas.
- Análise das evidências produzidas durante os experimentos.
- Identificação de medidas que ajudam a reduzir os riscos de acesso não autorizado.

O projeto também busca relacionar os resultados dos testes com práticas de proteção que podem ser aplicadas em ambientes de redes e sistemas corporativos.

## 2. Estrutura do ambiente virtual

Para manter os experimentos separados de sistemas reais, foi utilizada uma arquitetura baseada em máquinas virtuais.

| Equipamento | Função | Sistema |
|---|---|---|
| Kali Linux | Máquina utilizada nos testes | Kali Linux 2024.x |
| Metasploitable 2 | Sistema vulnerável de laboratório | Ubuntu 8.04 modificado |

A comunicação entre as máquinas foi realizada por meio do recurso Host-Only do VirtualBox.

Essa configuração permite restringir a comunicação à rede interna criada para o laboratório.

## 3. Preparação das ferramentas

O ambiente foi organizado utilizando o VirtualBox, com uma interface de rede Host-Only para cada máquina virtual.

As ferramentas consideradas no exercício incluem:

- Kali Linux;
- Medusa;
- Nmap;
- Enum4linux;
- SMBClient;
- Burp Suite;
- DVWA.

Também foi utilizada uma máquina Metasploitable 2, que disponibiliza serviços intencionalmente vulneráveis para atividades de treinamento.

O DVWA foi utilizado como aplicação de demonstração para estudar questões relacionadas à segurança de formulários de autenticação.

## 4. Etapas dos experimentos

### Cenário 1 — Análise de autenticação FTP

O primeiro experimento foi direcionado ao serviço FTP disponibilizado pela máquina Metasploitable 2.

A atividade teve como objetivo observar os riscos associados a serviços que utilizam credenciais fracas ou configurações inadequadas de autenticação.

Foi utilizada a ferramenta Medusa como recurso de demonstração, permitindo analisar os resultados obtidos durante os testes controlados.

A validação foi documentada por meio de evidências produzidas no próprio ambiente virtual.

**Principal ponto observado:** a utilização de credenciais simples ou padrões pode comprometer a segurança de serviços que não possuem mecanismos adequados de proteção.

### Cenário 2 — Avaliação de formulário de autenticação web

O segundo cenário envolveu o DVWA (Damn Vulnerable Web Application), uma aplicação desenvolvida especificamente para estudos de segurança.

A análise foi direcionada ao formulário de login, considerando aspectos como:

- Funcionamento das requisições HTTP.
- Identificação dos campos utilizados na autenticação.
- Comportamento das mensagens de erro.
- Gerenciamento de sessões.
- Importância dos mecanismos de proteção contra tentativas automatizadas.

Durante os testes, também foi possível observar a influência dos tokens CSRF na validação das requisições.

Uma das dificuldades encontradas foi compreender que ferramentas de automação não necessariamente conseguem lidar com mecanismos dinâmicos de sessão e proteção presentes em aplicações web.

**Principal aprendizado:** a segurança de um formulário não depende apenas da complexidade da senha, mas também da implementação de mecanismos adicionais de proteção.

### Cenário 3 — Segurança do serviço SMB

O último cenário foi dedicado à análise do serviço SMB, utilizado para compartilhamento de arquivos e recursos em redes.

O estudo abordou a possibilidade de exposição de informações sobre usuários e a importância de proteger os mecanismos de autenticação desse serviço.

Foram observados aspectos relacionados a:

- Identificação de contas disponíveis no ambiente de laboratório.
- Exposição de informações sobre usuários.
- Segurança das configurações do Samba.
- Riscos relacionados à reutilização de senhas.
- Diferenças entre tentativas tradicionais de força bruta e password spraying.

O password spraying foi estudado conceitualmente como uma técnica que utiliza um conjunto reduzido de senhas comuns em diferentes contas.

**Principal aprendizado:** mecanismos de proteção precisam considerar não apenas a quantidade de tentativas realizadas contra uma conta, mas também padrões de autenticação suspeitos em todo o ambiente.

## 5. Materiais utilizados nos testes

O projeto conta com listas de dados destinadas aos experimentos, organizadas de acordo com cada cenário.

A estrutura contempla:

- `usuarios.txt`: arquivo com identificadores de usuários utilizados no laboratório.
- `senhas.txt`: conjunto de credenciais fictícias para os testes.
- `senhas_spray.txt`: lista reduzida utilizada na demonstração conceitual de password spraying.

Os arquivos foram preparados para manter os experimentos simples e facilitar a análise dos resultados.

## 6. Resultados observados

Os testes permitiram identificar diferentes situações relacionadas à segurança dos mecanismos de autenticação.

| Cenário | Serviço analisado | Resultado documentado |
|---|---|---|
| 1 | FTP | Identificação de credenciais de teste |
| 2 | DVWA | Estudo do formulário de autenticação |
| 3 | SMB | Análise da exposição de usuários e autenticação |

As evidências visuais das atividades estão organizadas na pasta `images/`.

O conjunto de resultados demonstra como configurações inadequadas e credenciais frágeis podem aumentar os riscos de comprometimento de um sistema.

## 7. Recomendações de segurança

A partir dos pontos observados, algumas medidas podem contribuir para fortalecer os serviços analisados.

**Proteção de serviços FTP**

- Evitar a utilização de contas e senhas padrão.
- Substituir FTP sem criptografia por alternativas seguras, como SFTP ou FTPS.
- Aplicar políticas adequadas de autenticação.

**Segurança de aplicações web**

- Implementar limites para tentativas de autenticação.
- Utilizar autenticação multifator (MFA).
- Adotar mecanismos de CAPTCHA quando apropriado.
- Implementar corretamente tokens CSRF.
- Monitorar tentativas repetidas de acesso.

**Proteção do serviço SMB**

- Restringir acessos anônimos.
- Desabilitar protocolos antigos e inseguros.
- Aplicar regras de firewall.
- Restringir permissões de compartilhamento.
- Manter os serviços atualizados.

**Monitoramento e controle de acessos**

- Registrar eventos de autenticação.
- Identificar padrões incomuns de tentativas de login.
- Utilizar ferramentas de monitoramento e detecção.
- Aplicar políticas de bloqueio de contas de maneira criteriosa.

## 8. Conhecimentos desenvolvidos

A realização desta atividade contribuiu para ampliar o conhecimento sobre segurança de redes e mecanismos de autenticação.

Entre os principais aprendizados estão:

- Compreensão dos conceitos de força bruta e password spraying.
- Familiarização com ferramentas utilizadas em auditorias de segurança.
- Importância do reconhecimento de serviços e portas.
- Identificação de fragilidades em mecanismos de autenticação.
- Compreensão dos riscos associados a senhas fracas.
- Importância de mecanismos de proteção contra acessos não autorizados.
- Utilização de máquinas virtuais para realização de experimentos seguros.

Outro ponto importante foi perceber que a segurança de um sistema depende de vários fatores, incluindo configurações técnicas, políticas de acesso e comportamento dos usuários.

## 9. Organização dos arquivos

A estrutura do repositório foi organizada da seguinte maneira:

```text
projeto-medusa/
│
├── README.md
│
├── wordlists/
│   ├── usuarios.txt
│   ├── senhas.txt
│   └── senhas_spray.txt
│
├── scripts/
│   ├── lab_recon.sh
│   └── dvwa_bruteforce.py
│
└── images/
    ├── 01-topologia-rede.png
    ├── 02-nmap-scan.png
    ├── 03-medusa-ftp.png
    ├── 04-dvwa-login.png
    └── 05-medusa-smb.png
```

## 10. Fontes de consulta

Durante o desenvolvimento, foram considerados materiais de documentação e estudo relacionados às ferramentas utilizadas:

- Kali Linux — documentação oficial.
- Medusa — documentação da ferramenta.
- Nmap — manual oficial.
- Metasploitable 2 — documentação da Rapid7.
- DVWA — Damn Vulnerable Web Application.
- OWASP — materiais sobre proteção de mecanismos de autenticação.
- Digital Innovation One — desafio prático sobre ataques de força bruta com Medusa e Kali Linux.

## Considerações finais

O laboratório permitiu estudar, de forma prática e controlada, algumas das fragilidades que podem estar presentes em serviços de autenticação.

A experiência também reforçou a importância de compreender como ferramentas de auditoria funcionam e, principalmente, como seus conhecimentos podem ser utilizados para identificar vulnerabilidades e melhorar a segurança de sistemas.

Este projeto representa uma etapa de desenvolvimento na área de cibersegurança, reunindo conhecimentos teóricos, experimentação em laboratório e documentação técnica.
