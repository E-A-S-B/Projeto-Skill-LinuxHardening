
# DIO Agent — Linux Security & Hardening

Especialização do DIO Agent em auditoria de segurança, análise de vulnerabilidades e fortalecimento de servidores Linux, com foco inicial em Ubuntu Server.

O projeto faz parte do desafio prático do bootcamp **Santander Cibersegurança do Zero à Prática**, da DIO.

## 1. Sobre o projeto

O objetivo deste projeto é transformar o DIO Agent em um assistente especializado em segurança de infraestrutura Linux.

A especialização foi desenvolvida por meio de arquivos de instrução, conhecimento e configuração, sem treinamento ou modificação dos parâmetros de um modelo de inteligência artificial.

A proposta é fazer com que o agente se comporte como um auditor de segurança: antes de recomendar alterações, ele deve compreender o ambiente, investigar possíveis vulnerabilidades, avaliar riscos e apresentar medidas de correção fundamentadas.

O foco inicial é o Ubuntu Server, embora diversos conceitos e procedimentos sejam aplicáveis a outras distribuições Linux.

## 2. Especialização desenvolvida

A especialização principal é **Linux Server Hardening**, voltada à auditoria e ao fortalecimento de servidores Linux.

O agente deve ser capaz de auxiliar nas seguintes atividades:

- Levantamento de informações sobre o ambiente.
- Auditoria de usuários, grupos e privilégios.
- Análise das configurações de SSH.
- Avaliação de firewall e exposição de serviços.
- Verificação de atualizações e gerenciamento de pacotes.
- Análise de serviços e processos em execução.
- Revisão de permissões de arquivos e diretórios.
- Avaliação de mecanismos de segurança, como AppArmor.
- Análise de registros e monitoramento.
- Recomendações de backup e recuperação.
- Planejamento e validação de correções.

### Metodologia de análise

A auditoria segue um processo dividido em etapas:

1. **Levantamento de contexto:** identificação do sistema, finalidade, exposição e restrições operacionais.
2. **Reconhecimento:** coleta de informações sobre a configuração do servidor.
3. **Auditoria:** identificação de vulnerabilidades e configurações potencialmente inseguras.
4. **Avaliação de riscos:** análise de impacto, probabilidade e severidade.
5. **Planejamento:** elaboração de recomendações de correção.
6. **Validação:** verificação dos resultados após as intervenções.

O agente deve diferenciar vulnerabilidades confirmadas, suspeitas, ausência de evidências suficientes e recomendações preventivas.

### Critérios de segurança

A especialização adota os seguintes princípios:

- Princípio do menor privilégio.
- Defesa em profundidade.
- Redução da superfície de ataque.
- Preservação da confidencialidade, integridade e disponibilidade.
- Priorização de evidências verificáveis.
- Reversibilidade das alterações.
- Proteção da disponibilidade dos serviços.

O agente não deve recomendar intervenções sem considerar seus possíveis efeitos colaterais.

## 3. Estrutura do projeto

A organização dos arquivos foi planejada da seguinte maneira:

```text
dio-agent/
├── agent/
│   ├── knowledge/
│   │   └── linux-security.md
│   └── persona.md
├── skills/
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md
│   │   └── README.md
│   └── linux-hardening/
│       └── SKILL.md
├── AGENTS.md
└── README.md
```

### Arquivos criados e modificados

| Arquivo | Responsabilidade |
|---|---|
| `skills/linux-hardening/SKILL.md` | Define o procedimento de auditoria e hardening Linux. |
| `agent/knowledge/linux-security.md` | Reúne conhecimentos técnicos sobre segurança Linux. |
| `agent/knowledge/security-basics.md` | Apresenta fundamentos gerais de segurança da informação. |
| `agent/persona.md` | Define o comportamento e a postura do agente especializado. |
| `AGENTS.md` | Orienta o agente e registra as skills disponíveis. |

**Observação:** a estrutura acima representa a organização planejada para o projeto. Os arquivos indicados como pendentes devem ser adicionados antes de considerar a estrutura completa.

## 4. Tecnologias e ferramentas

O projeto utiliza:

- **DIO Agent:** agente de inteligência artificial utilizado como base.
- **Hermes:** harness utilizado para executar e interagir com o agente.
- **Markdown:** formato utilizado para definir instruções, conhecimentos e especializações.
- **Ubuntu Server:** ambiente Linux de referência para os testes.
- **Visual Studio Code:** ambiente de desenvolvimento.

Ferramentas Linux relevantes para as auditorias:

- APT e DPKG.
- SSH e OpenSSH.
- UFW e nftables.
- systemd e journalctl.
- AppArmor.
- auditd.

## 5. Como executar

### Pré-requisitos

- Git.
- Visual Studio Code.
- Hermes instalado e configurado.
- Ambiente Linux disponível para testes, preferencialmente uma máquina virtual com Ubuntu Server.

### Obter o projeto

Clone o repositório:

```bash
git clone https://github.com/E-A-S-B/Projeto-Skill-LinuxHardening
```

Entre na pasta:

```bash
cd (https://github.com/E-A-S-B/Projeto-Skill-LinuxHardening)
```

### Executar o agente

Com o Hermes instalado e configurado conforme sua documentação oficial, abra o terminal na raiz do projeto e execute:

```bash
hermes
```

É importante iniciar o agente dentro da pasta do projeto para que ele tenha acesso aos arquivos de instrução e especialização.

**Documentação:**
- [Repositório original do DIO Agent](https://github.com/digitalinnovationone/dio-agent)
- [Documentação do Hermes](https://hermesagent.nousresearch.com/)

## 6. Testes e validação

A validação da especialização deve verificar não apenas a capacidade de responder a perguntas técnicas, mas também se o agente segue corretamente o procedimento definido em sua skill.

Os testes previstos incluem:

### Teste 1 — Reconhecimento da especialização

Verificar se o agente identifica a skill `linux-hardening` e compreende seus objetivos e procedimentos.

### Teste 2 — Levantamento de contexto

Apresentar um cenário de servidor Ubuntu exposto à internet e verificar se o agente solicita informações antes de recomendar intervenções.

### Teste 3 — Auditoria prática

Fornecer informações coletadas de um servidor de laboratório e avaliar a capacidade de identificar configurações que mereçam investigação.

### Teste 4 — Planejamento de correções

Apresentar problemas hipotéticos e verificar se o agente consegue elaborar recomendações justificadas, considerando riscos e efeitos colaterais.

### Teste 5 — Validação

Apresentar os resultados posteriores às correções e verificar se o agente consegue comparar as configurações anteriores e atuais.

Os testes devem ser realizados exclusivamente em sistemas próprios ou em ambientes para os quais exista autorização.

### Evidências dos testes

*Esta seção será atualizada conforme os testes forem realizados.*

- [ ] Captura de tela do agente reconhecendo a especialização.
- [ ] Captura de tela do levantamento de contexto.
- [ ] Exemplo de auditoria de um servidor de laboratório.
- [ ] Exemplo de relatório de vulnerabilidades.
- [ ] Exemplo de validação de uma correção.

## 7. Limitações e melhorias futuras

Esta é uma especialização em desenvolvimento. As recomendações produzidas pelo agente dependem das informações fornecidas, da qualidade das instruções e da documentação disponível.

O agente não substitui ferramentas especializadas de auditoria, verificações independentes ou a avaliação de um profissional responsável pelo ambiente.

Possíveis melhorias futuras:

- Incorporar referências do CIS Ubuntu Linux Benchmark.
- Desenvolver uma skill específica para auditoria de redes.
- Integrar verificações de segurança ao fluxo DevSecOps.
- Desenvolver uma especialização para resposta a incidentes.
- Melhorar a padronização dos relatórios.
- Expandir o suporte para outras distribuições Linux.
- Criar cenários de testes automatizados.

## 8. Referências

- [DIO Agent — Repositório original](https://github.com/digitalinnovationone/dio-agent)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Ubuntu Security](https://ubuntu.com/security)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [OpenSSH Manual](https://www.openssh.com/manual.html)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [MITRE ATT&CK](https://attack.mitre.org/)

## 9. Autor

**E-A-S-B**

Projeto desenvolvido como parte do bootcamp Santander Cibersegurança do Zero à Prática, da DIO.

---

*Este projeto possui finalidade educacional e defensiva. Todas as atividades práticas devem ser realizadas em ambientes próprios ou devidamente autorizados.*
