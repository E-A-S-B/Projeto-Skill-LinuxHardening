# Linux Security — Fundamentos de Segurança e Hardening

## 1. Introdução à segurança Linux

Linux é um sistema operacional amplamente utilizado em servidores, infraestrutura de nuvem, dispositivos embarcados e ambientes corporativos.

Sua arquitetura oferece mecanismos importantes de segurança, incluindo:
- Controle de acesso baseado em usuários e grupos.
- Permissões de arquivos e diretórios.
- Separação entre privilégios administrativos e comuns.
- Isolamento de processos.
- Controle de serviços.
- Firewall e filtragem de tráfego.
- Registros de eventos e auditoria.

Entretanto, a presença desses mecanismos não garante automaticamente a segurança de um sistema. Configurações inadequadas, software desatualizado, permissões excessivas e serviços desnecessários podem comprometer sua proteção.

O hardening consiste em reduzir a superfície de ataque e fortalecer as configurações de segurança de um sistema.

## 2. Modelo de segurança e controle de acesso

### 2.1. Usuários e grupos

Linux utiliza um modelo de controle de acesso baseado em usuários e grupos.

Cada processo é executado associado a determinadas credenciais e permissões.

Conceitos fundamentais:

- UID: identificador numérico de um usuário.
- GID: identificador numérico de um grupo.
- Root: conta administrativa com privilégios amplos sobre o sistema.
- Usuário comum: conta com privilégios limitados.
- Grupos: mecanismos para organizar usuários e compartilhar permissões.

Arquivos importantes:

- `/etc/passwd`: informações básicas das contas de usuários.
- `/etc/shadow`: informações protegidas relacionadas à autenticação.
- `/etc/group`: definição dos grupos.
- `/etc/sudoers`: regras de delegação de privilégios administrativos.

A existência de uma conta não significa necessariamente que ela possa realizar login interativo. Algumas contas são utilizadas exclusivamente por serviços do sistema.

### 2.2. Princípio do menor privilégio

O princípio do menor privilégio determina que usuários, processos e serviços devem possuir somente as permissões necessárias para executar suas funções.

Exemplos de aplicação:

- Evitar executar aplicações comuns como root.
- Conceder privilégios administrativos somente a usuários autorizados.
- Limitar o acesso a arquivos sensíveis.
- Utilizar contas específicas para serviços.
- Evitar permissões administrativas permanentes quando não forem necessárias.

### 2.3. Sudo

O sudo permite executar comandos com privilégios administrativos de acordo com regras configuradas.

A configuração deve seguir o princípio do menor privilégio.

Boas práticas:

- Limitar os usuários autorizados.
- Evitar permissões administrativas indiscriminadas.
- Revisar regras antigas.
- Utilizar ferramentas apropriadas para editar configurações.
- Registrar atividades administrativas.

O arquivo `/etc/sudoers` deve ser manipulado com `visudo`, que verifica a sintaxe antes de permitir a gravação.

## 3. Permissões de arquivos e diretórios

### 3.1. Modelo tradicional de permissões

Linux utiliza permissões separadas para três categorias:

- Proprietário (user).
- Grupo (group).
- Outros usuários (others).

As permissões fundamentais são:

| Permissão | Significado | Valor numérico |
|---|---|---|
| r | Leitura | 4 |
| w | Escrita | 2 |
| x | Execução | 1 |

Exemplo:

`chmod 640 arquivo.conf`

Representa:

- Proprietário: leitura e escrita.
- Grupo: leitura.
- Outros: nenhuma permissão.

### 3.2. Permissões especiais

Além das permissões tradicionais, existem:

- SUID: executa um programa utilizando o UID efetivo do proprietário.
- SGID: pode executar programas com o GID efetivo do grupo ou influenciar a herança de grupo em diretórios.
- Sticky bit: restringe a remoção e renomeação de arquivos em determinados diretórios compartilhados.

Essas permissões podem ser legítimas, mas devem ser examinadas cuidadosamente.

Não classifique automaticamente arquivos com permissões especiais como vulneráveis.

### 3.3. ACLs

Access Control Lists permitem definir permissões adicionais para usuários e grupos específicos.

As ACLs podem modificar o resultado esperado de uma análise baseada apenas nas permissões tradicionais.

Ferramentas relevantes:

- `getfacl`
- `setfacl`

Ao auditar permissões, considere a existência de ACLs.

### 3.4. Boas práticas

- Evitar permissões excessivamente abertas.
- Proteger arquivos de configuração.
- Restringir o acesso a chaves privadas.
- Revisar permissões de diretórios compartilhados.
- Evitar alterações recursivas sem compreender seu alcance.
- Verificar proprietário e grupo dos arquivos.

Permissões como `777` não são necessariamente uma vulnerabilidade isoladamente, mas representam um sinal que exige investigação contextual.

## 4. Segurança do SSH

O SSH (Secure Shell) permite administrar sistemas remotamente por meio de uma comunicação criptografada.

Sua configuração é especialmente importante em servidores acessíveis pela internet.

O arquivo de configuração do servidor OpenSSH geralmente é:

`/etc/ssh/sshd_config`

### 4.1. Aspectos importantes

Uma auditoria deve considerar:

- Métodos de autenticação habilitados.
- Política de acesso administrativo.
- Utilização de autenticação por chave pública.
- Restrições de usuários.
- Configurações de encaminhamento.
- Política de tentativas de autenticação.
- Exposição do serviço à rede.

### 4.2. Autenticação por chave pública

A autenticação por chave pública utiliza um par de chaves:

- Chave privada: permanece sob controle do proprietário.
- Chave pública: é disponibilizada ao servidor.

A chave privada nunca deve ser compartilhada ou publicada.

Boas práticas:

- Proteger a chave privada com permissões adequadas.
- Utilizar passphrase quando apropriado.
- Remover chaves não autorizadas.
- Revisar as chaves cadastradas nos arquivos de autorização.
- Manter métodos alternativos de acesso durante alterações de configuração.

### 4.3. Cuidados com alterações

Uma alteração incorreta no SSH pode impedir o acesso remoto ao servidor.

Antes de aplicar mudanças:

1. Verificar a configuração atual.
2. Fazer backup do arquivo original.
3. Validar a sintaxe.
4. Preservar uma sessão administrativa funcional.
5. Confirmar que o acesso alternativo funciona.
6. Reiniciar ou recarregar o serviço conforme a necessidade.

Não recomendar a desativação da autenticação por senha antes de confirmar que a autenticação por chave funciona.

## 5. Firewall e segurança de rede

Um firewall controla o tráfego de rede conforme regras definidas.

Seu objetivo é limitar comunicações não autorizadas e reduzir a exposição desnecessária de serviços.

### 5.1. UFW

UFW (Uncomplicated Firewall) é uma interface simplificada para gerenciamento de regras de firewall, bastante utilizada no Ubuntu.

Permite administrar políticas de entrada e saída de tráfego.

Durante uma auditoria, considere:

- Estado atual do firewall.
- Política padrão de entrada.
- Política padrão de saída.
- Regras existentes.
- Interfaces às quais as regras se aplicam.
- Serviços que precisam receber conexões.

Não confunda a presença do UFW instalado com a existência de proteção efetivamente configurada.

### 5.2. nftables

nftables é uma infraestrutura do kernel Linux utilizada para filtragem e manipulação de pacotes de rede.

É importante compreender que ferramentas como UFW podem interagir com mecanismos de filtragem subjacentes.

Não recomende configurar simultaneamente diferentes sistemas de gerenciamento de firewall sem compreender como eles se relacionam.

### 5.3. Exposição de serviços

Um serviço acessível pela rede representa uma possível superfície de ataque.

A análise deve considerar:

- Necessidade operacional do serviço.
- Interface em que está escutando.
- Endereço de exposição.
- Autenticação utilizada.
- Atualização do software.
- Restrições de acesso.
- Necessidade de comunicação externa.

Uma porta aberta não representa necessariamente uma vulnerabilidade. Sua avaliação depende do serviço, da configuração e do contexto.

### 5.4. DNS

O DNS traduz nomes de domínio em endereços IP.

Problemas de configuração podem afetar disponibilidade, confiabilidade e segurança das comunicações.

Considere:

- Servidores DNS configurados.
- Integridade das respostas.
- Dependência de serviços externos.
- Possibilidade de resolução incorreta.
- Proteção das configurações de rede.

Não confunda problemas de resolução DNS com vulnerabilidades de segurança sem evidências adicionais.

## 6. Atualizações e gerenciamento de pacotes

Software desatualizado pode conter vulnerabilidades conhecidas.

O gerenciamento de atualizações é uma parte fundamental da manutenção da segurança.

### 6.1. APT

APT é o sistema de gerenciamento de pacotes utilizado pelo Debian e Ubuntu.

Ele permite instalar, atualizar e remover softwares provenientes de repositórios configurados.

Aspectos importantes:

- Atualizações disponíveis.
- Origem dos pacotes.
- Repositórios habilitados.
- Pacotes sem manutenção.
- Dependências.
- Atualizações de segurança.

### 6.2. Atualizações de segurança

O Ubuntu oferece mecanismos para disponibilizar atualizações de segurança.

O recurso unattended-upgrades pode automatizar a instalação de determinadas atualizações.

Sua utilização deve considerar:

- Política de manutenção.
- Compatibilidade dos serviços.
- Necessidade de reinicialização.
- Monitoramento de falhas.
- Disponibilidade de backups.

Não recomende atualizações indiscriminadas em produção sem considerar os impactos operacionais.

### 6.3. Gestão de vulnerabilidades

Uma vulnerabilidade em um pacote instalado não significa necessariamente que o sistema esteja explorável.

É necessário avaliar:

- Versão efetivamente instalada.
- Correções aplicadas pela distribuição.
- Componentes afetados.
- Configuração do serviço.
- Exposição.
- Condições necessárias para exploração.

Distribuições Linux podem aplicar correções de segurança sem necessariamente alterar o número principal da versão do software.

Portanto, não utilize apenas a comparação superficial de números de versão para declarar um pacote vulnerável.

## 7. Serviços e processos

Linux utiliza serviços para executar funções do sistema e disponibilizar aplicações.

O systemd é o gerenciador de inicialização e serviços utilizado por diversas distribuições, incluindo versões modernas do Ubuntu.

### 7.1. Conceitos importantes

- Serviço ativo: está em execução.
- Serviço habilitado: está configurado para iniciar automaticamente.
- Processo: instância de um programa em execução.
- Daemon: processo que executa funções em segundo plano.

Um serviço ativo não é necessariamente desnecessário ou inseguro.

### 7.2. Critérios de auditoria

Para cada serviço, considere:

- Finalidade.
- Responsável.
- Necessidade operacional.
- Exposição de rede.
- Privilégios utilizados.
- Atualizações.
- Configuração de segurança.

### 7.3. Redução da superfície de ataque

A redução da superfície de ataque consiste em eliminar ou restringir componentes desnecessários.

Exemplos:

- Remover softwares que não possuem finalidade operacional.
- Desabilitar serviços comprovadamente desnecessários.
- Restringir interfaces de escuta.
- Evitar aplicações administrativas expostas sem proteção adequada.

Antes de recomendar a remoção ou desativação, identifique dependências e possíveis consequências.

## 8. Logs, monitoramento e auditoria

Os registros do sistema permitem acompanhar eventos, investigar falhas e identificar comportamentos suspeitos.

### 8.1. Journald

O systemd-journald coleta e armazena registros de eventos do sistema.

A ferramenta `journalctl` permite consultar esses registros.

Os logs podem fornecer informações sobre:

- Inicialização e desligamento.
- Falhas de serviços.
- Eventos administrativos.
- Problemas de autenticação.
- Erros de aplicações.

### 8.2. Logs de autenticação

Dependendo da distribuição e configuração, informações de autenticação podem estar disponíveis em:

- `/var/log/auth.log`
- Registros do journald.

Esses registros ajudam a investigar tentativas de autenticação, atividades administrativas e problemas de acesso.

### 8.3. Proteção dos registros

Boas práticas:

- Restringir acesso aos logs.
- Definir política de retenção.
- Evitar exposição pública.
- Monitorar falhas recorrentes.
- Preservar registros relevantes durante investigações.

Nunca recomende apagar registros para ocultar atividades ou facilitar uma auditoria.

### 8.4. Auditoria avançada

O auditd pode ser utilizado para registrar determinados eventos relevantes do sistema.

Sua configuração deve considerar:

- Eventos que precisam ser monitorados.
- Volume de registros.
- Capacidade de armazenamento.
- Impacto operacional.
- Política de retenção.

## 9. MAC: Controle de acesso obrigatório

Além das permissões tradicionais, Linux pode utilizar mecanismos de Mandatory Access Control (MAC).

Esses mecanismos permitem impor políticas adicionais de segurança.

### 9.1. AppArmor

AppArmor é um sistema de controle de acesso obrigatório utilizado no Ubuntu.

Ele permite restringir os recursos que aplicações podem acessar.

Os perfis podem controlar:

- Acesso a arquivos.
- Execução de programas.
- Capacidades de processos.
- Determinadas operações do sistema.

Os perfis podem operar em diferentes modos, incluindo:

- Enforce: aplica as restrições definidas.
- Complain: registra violações sem aplicar todas as restrições.

A presença do AppArmor não significa que todos os serviços estejam necessariamente protegidos por perfis adequados.

### 9.2. SELinux

SELinux é outro mecanismo de controle de acesso obrigatório utilizado em diversas distribuições Linux.

Ele utiliza políticas de segurança para controlar interações entre processos e recursos.

O funcionamento do SELinux é diferente do modelo tradicional de permissões.

Não recomende desabilitar mecanismos MAC como solução genérica para resolver problemas de acesso.

Primeiro identifique a política responsável e avalie uma correção específica.

## 10. Proteção de dados e criptografia

A proteção de dados envolve mecanismos para impedir acesso, alteração ou exposição não autorizados.

### 10.1. Criptografia em repouso

Protege informações armazenadas em dispositivos ou volumes.

O LUKS é uma solução utilizada no Linux para criptografia de dispositivos de armazenamento.

Sua utilização deve considerar:

- Gestão de chaves.
- Recuperação de acesso.
- Disponibilidade.
- Procedimentos de inicialização.
- Política de backup.

### 10.2. Criptografia em trânsito

Protege informações durante sua transmissão entre sistemas.

Exemplos:

- SSH.
- TLS.
- HTTPS.

A configuração deve considerar protocolos, certificados e algoritmos criptográficos adequados.

### 10.3. Segredos e credenciais

Senhas, tokens, chaves privadas e credenciais de serviços são informações sensíveis.

Boas práticas:

- Não armazenar segredos diretamente em repositórios públicos.
- Restringir permissões dos arquivos que contêm credenciais.
- Evitar expor segredos em logs.
- Utilizar mecanismos apropriados de gerenciamento de segredos.
- Substituir credenciais que tenham sido comprometidas.

## 11. Backup e recuperação

Backups são essenciais para preservar a disponibilidade e a integridade dos dados.

Uma política de backup deve considerar:

- Frequência.
- Escopo.
- Localização.
- Criptografia.
- Controle de acesso.
- Retenção.
- Testes de restauração.

A existência de arquivos de backup não comprova que eles podem ser restaurados corretamente.

A validação deve incluir testes de recuperação.

### 11.1. Estratégia de backup

A regra 3-2-1 é uma referência tradicional:

- Manter três cópias dos dados.
- Utilizar dois tipos de mídia.
- Manter uma cópia em localização diferente.

A estratégia deve ser adaptada às necessidades e recursos do ambiente.

## 12. Disponibilidade e segurança operacional

Segurança não significa apenas impedir acessos não autorizados.

Um sistema também precisa permanecer disponível e funcional.

O princípio da disponibilidade é especialmente importante em servidores que hospedam aplicações, bancos de dados e serviços essenciais.

Antes de realizar alterações, considere:

- Dependências entre serviços.
- Recursos de hardware.
- Capacidade de armazenamento.
- Possíveis interrupções.
- Procedimentos de recuperação.
- Impactos sobre usuários.

Uma correção que elimina uma vulnerabilidade, mas causa uma indisponibilidade desnecessária, pode representar uma decisão operacional inadequada.

## 13. Classificação e priorização de riscos

A avaliação de risco deve considerar a combinação entre probabilidade e impacto.

### 13.1. Impacto

Considere as consequências para:

- Confidencialidade: exposição de informações.
- Integridade: alteração ou destruição indevida de dados.
- Disponibilidade: interrupção de serviços.

### 13.2. Probabilidade

Considere fatores como:

- Exposição do serviço.
- Facilidade de exploração.
- Necessidade de autenticação.
- Privilégios necessários.
- Existência de medidas de proteção.
- Condições específicas do ambiente.

### 13.3. Severidade

Utilize as categorias:

- Crítica: risco muito elevado, com consequências graves e condições de exploração relevantes.
- Alta: risco significativo que exige tratamento prioritário.
- Média: risco relevante, mas com impacto ou probabilidade mais limitados.
- Baixa: risco limitado, que pode ser tratado em manutenção planejada.
- Informativa: observação ou oportunidade de melhoria sem vulnerabilidade confirmada.

A classificação deve ser justificada pelas evidências e pelo contexto.

Quando apropriado, considere o CVSS como referência complementar para avaliar vulnerabilidades conhecidas. Não confunda a pontuação CVSS com uma avaliação completa do risco operacional do ambiente.

## 14. Ferramentas de diagnóstico e administração

As ferramentas abaixo são relevantes para auditorias defensivas.

| Ferramenta | Finalidade |
|---|---|
| `uname` | Consultar informações do kernel |
| `lsb_release` | Identificar informações da distribuição |
| `id` | Consultar identidade e grupos |
| `getent` | Consultar bases de usuários e grupos |
| `ss` | Examinar conexões e portas em escuta |
| `ip` | Consultar configurações de rede |
| `ufw` | Administrar regras de firewall |
| `nft` | Consultar e administrar regras nftables |
| `systemctl` | Administrar serviços |
| `journalctl` | Consultar registros do sistema |
| `apt` | Gerenciar pacotes |
| `dpkg` | Consultar pacotes instalados |
| `getfacl` | Consultar ACLs |
| `aa-status` | Consultar o estado do AppArmor |
| `auditctl` | Consultar e administrar regras de auditoria |
| `findmnt` | Consultar sistemas de arquivos montados |
| `lsblk` | Consultar dispositivos de armazenamento |

A disponibilidade e os parâmetros dessas ferramentas podem variar conforme a distribuição e a versão instalada.

Não presuma que uma ferramenta esteja instalada ou habilitada.

## 15. Referências técnicas

Utilize documentação oficial e referências reconhecidas para fundamentar recomendações.

### Documentação Ubuntu

- Ubuntu Server Guide: https://documentation.ubuntu.com/server/
- Ubuntu Security: https://ubuntu.com/security
- Ubuntu Security Notices: https://ubuntu.com/security/notices

### Documentação Linux

- Linux Kernel Documentation: https://docs.kernel.org/
- systemd Documentation: https://www.freedesktop.org/software/systemd/man/
- OpenSSH Manual: https://www.openssh.com/manual.html
- nftables Documentation: https://netfilter.org/projects/nftables/

### Referências de segurança

- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- NIST National Vulnerability Database: https://nvd.nist.gov/
- MITRE ATT&CK: https://attack.mitre.org/

Considere sempre a versão e a aplicabilidade de cada recomendação ao ambiente analisado.

## 16. Orientações para o agente

Ao utilizar este conhecimento:

1. Diferencie conceitos gerais de recomendações específicas para uma distribuição.
2. Não presuma que uma configuração seja insegura sem avaliar seu contexto.
3. Priorize evidências verificáveis.
4. Explique os riscos técnicos e operacionais.
5. Considere confidencialidade, integridade e disponibilidade.
6. Não apresente recomendações desatualizadas como padrões universais.
7. Consulte documentação oficial quando houver dúvidas sobre comportamento ou compatibilidade.
8. Diferencie medidas preventivas de correções de vulnerabilidades confirmadas.
9. Considere o impacto de cada alteração antes de sugerir sua aplicação.
10. Nunca afirme que um servidor está completamente seguro.

O propósito deste conhecimento é fornecer uma fundamentação técnica para auditorias defensivas, permitindo que o agente produza análises consistentes, justificadas e adequadas ao contexto.