<p align="center">
  <img src="https://raw.githubusercontent.com/iAmNotLins/iAmNotLins/4b65064daf98b9c6ffd2156e34306b3bdd0b7412/assets/header.svg" width="100%" alt="Leonardo Lins Vidal, DevOps Jr na Kirvano. AWS, Terraform e GitHub Actions. AWS Certified Solutions Architect – Associate (SAA-C03) concluída. Experiências, stack e projetos na versão em texto abaixo." />
</p>

## `$ snake --eat=contributions`

<p align="center">
  <img src="./assets/contribution-snake.svg" width="100%" alt="Cobrinha verde percorrendo o calendário de contribuições de iAmNotLins no GitHub." />
</p>

## `$ ssh connect`

<p align="center">
  <a href="https://www.linkedin.com/in/leonardolinsvidal">LinkedIn</a> ·
  <a href="mailto:leonardolinsvv17@gmail.com">E-mail</a> ·
  <a href="https://github.com/iAmNotLins/metabase-deploy">Projeto Metabase</a>
</p>

<details>
<summary><strong>$ cat ~/profile.md</strong> · Experiências, stack, projetos e formação em texto</summary>

## `$ whoami`

Sou **Leonardo Lins Vidal**, **DevOps Jr na Kirvano**, uma plataforma de vendas de produtos digitais. Comecei em TI atendendo hospedagens Linux. Hoje trabalho com infraestrutura AWS em produção, desde o código Terraform que define um serviço até o pipeline que publica a imagem e o alarme que avisa quando o deploy falha.

## `$ cat ~/impact.log`

| ECS Fargate | DynamoDB | CI/CD |
| :--- | :--- | :--- |
| Migrei **11 serviços** de x86 para ARM64. O balanceador manteve alvos saudáveis em todas as viradas. | Conduzi a importação de **117 tabelas** para o Terraform em três ambientes. Os planos mostraram zero criação, alteração ou exclusão de tabelas. | Corrigi a autenticação no ECR Público em quatro aplicações. Acompanhei **129 deploys seguidos** sem recorrência do erro de limite de requisições (HTTP 429). |

## `$ ls -la ~/experience`

**Kirvano · DevOps Jr**  
Atuo em DevOps desde março de 2026, com promoção formal em agosto do mesmo ano.

| Frente | O que entreguei |
| :--- | :--- |
| **Computação e containers** | Migrei a área de membros de Lambda para ECS Fargate com Terraform e fiz a virada pelo CloudFront. Na migração para Graviton, adotei imagens base pré-construídas que reduziram o build em até dois minutos. |
| **Infraestrutura como código** | Trouxe recursos IAM e DynamoDB existentes para o Terraform. Para tabelas novas em homologação, criei uma automação que abre um pull request com o recurso a incorporar. |
| **CI/CD** | Migrei pipelines de CodeBuild e CodePipeline para GitHub Actions. Separei ambientes de deploy, substituí chaves estáticas por OIDC e fixei as versões das Actions por SHA. |
| **Dados e BI** | Provisionei clusters Aurora PostgreSQL, implantei o Metabase e migrei seu banco interno de MySQL para Aurora. Configurei o acesso do BI ao Athena com uma role entre contas AWS. |
| **CDN e acesso** | Migrei a distribuição de um SDK público para CloudFront com origem em um bucket S3 privado. Usei Twingate para dar acesso privado à plataforma de observabilidade. |
| **Segurança** | Reduzi permissões IAM com base no uso, configurei rotação de credenciais do Aurora no Secrets Manager e corrigi vulnerabilidades em imagens e dependências. |
| **Confiabilidade e custos** | Criei alertas de falha de deploy no ECS com EventBridge e SNS e alertas de custo em quatro contas AWS. Configurei validações de PR sob demanda em 11 repositórios para reduzir o consumo de minutos de CI. |
| **Automação com IA** | Uso Claude Code e Codex no levantamento e na revisão de mudanças. Delimito as permissões por tarefa, reviso os planos e valido o resultado antes de encerrar a mudança. |

**Minha trajetória até DevOps**

| Experiência | Trabalho que fiz |
| :--- | :--- |
| **Kirvano · Suporte Técnico Jr** | Entrei em 2025. Atendi e resolvi chamados no Jira Service Management e administrei contas, grupos e licenças no Google Workspace. |
| **Advanced Thermal Systems · Técnico de TI Jr** | De fevereiro de 2024 a março de 2025, migrei usuários para Active Directory, administrei servidores Windows e criei o inventário de máquinas e os guias de diagnóstico. |
| **Locaweb · Suporte técnico** | De julho de 2023 a janeiro de 2024, trabalhei com hospedagens PHP em Linux e investiguei problemas de DNS, certificados TLS, e-mail e permissões via SSH. |

## `$ ls ~/stack`

| Área | Tecnologias e práticas |
| :--- | :--- |
| **Computação e containers** | ECS Fargate (x86 e ARM64/Graviton), EC2, Lambda, Docker, Docker Compose, BuildKit e Amazon ECR |
| **Rede e distribuição** | VPC, Security Groups, Application Load Balancer, CloudFront, S3, ACM e DNS |
| **Infraestrutura como código** | Terraform, importação em lote, state remoto versionado, reconciliação de drift, TFLint e validação em pull requests. CloudFormation em ambientes legados. |
| **Entrega contínua** | Git, GitHub Actions, Environments, GitHub Apps, OIDC, rulesets e versionamento por tags. Migração de pipelines AWS CodeBuild e CodePipeline. |
| **Bancos e analytics** | Amazon RDS, Aurora PostgreSQL, MySQL, DynamoDB, Athena e Metabase |
| **Identidade e segurança** | IAM, Secrets Manager, KMS, CloudTrail, Systems Manager (SSM), Twingate e Cloudflare WAF. Dependabot, Aikido e varredura de imagens no ECR. |
| **Observabilidade e FinOps** | CloudWatch Logs, métricas e alarmes, Performance Insights, EventBridge, SNS e AWS Budgets |
| **Sistemas e automação** | Linux, Bash, Python e SSH. Na trajetória de suporte, Windows Server, Active Directory, Google Workspace e Jira Service Management. |
| **Agentes de IA** | Claude Code e Codex para levantamento de infraestrutura, implementação e revisão cruzada |

Em **EKS**, minha experiência é com acesso à plataforma e leitura de observabilidade com **Grafana, Loki e OpenTelemetry**. Em **Proxmox VE**, preparei storage LVM-thin para futuras VMs de runners de CI.

## `$ cat ~/certifications.txt`

| Certificação ou credencial | Status |
| :--- | :--- |
| **AWS Certified Solutions Architect – Associate · SAA-C03** | ✅ Concluída · [Ver credencial no Credly](https://www.credly.com/badges/3b8ff5cc-18ba-43e3-8955-471e99577982/public_url) |
| **AWS Certified Cloud Practitioner · CLF-C02** | ✅ Concluída |
| **AWS Certified AI Practitioner · AIF-C01** | ✅ Concluída |
| **GitHub Actions · GH-200** | ✅ Concluída |
| **FinOps Certified FOCUS Analyst 2026** | ✅ Concluída |
| **Databricks Academy Accreditation – Generative AI Fundamentals** | ✅ Concluída |
| **AWS Serverless Demonstrated** | ✅ Concluída |

<details>
<summary><strong>$ cat ~/education.txt</strong> · Formação, cursos e idiomas</summary>

- **Graduação em Gestão de Tecnologia da Informação**, UNINOVE (2022).
- **Técnico em Desenvolvimento de Sistemas**, ETEC / Centro Paula Souza (2024).
- **Cursos complementares** em Linux, Docker e GitHub Actions (DevOps Pro), redes (Cisco e Alura) e Scrum Foundation (CertiProf).
- **Idiomas** · Português nativo e inglês B1, com foco em leitura de documentação técnica.

</details>

## `$ ls ~/projects`

| Projeto | O que você encontra |
| :--- | :--- |
| **[metabase-deploy](https://github.com/iAmNotLins/metabase-deploy)** | Repositório público com a arquitetura e a operação do Metabase na AWS, incluindo Docker Compose, health checks, deploy por GitHub Actions e acesso via Twingate. |
| **JICA** | Aplicativo desktop em Tauri para organizar agentes Claude Code e Codex no Windows e no WSL, com quadro de tarefas e revisão cruzada. |
| **Vitalis** | Aplicativo local de hábitos e finanças com Tauri, React, TypeScript, Rust e SQLite. |
| **Jornada DevOps e @root.lins** | Mantenho um diário de estudos e produzo conteúdo em português sobre AWS e ferramentas DevOps para iniciantes. |

JICA e Vitalis são projetos pessoais. Defino a arquitetura, coordeno a implementação com agentes de IA e reviso as entregas.

## `$ tail -f ~/learning.log`

Minha próxima meta é a **HashiCorp Terraform Associate**. Também estou aprofundando Kubernetes e observabilidade para acompanhar o caminho de uma requisição entre serviços usando logs, métricas e traces.

## `$ ssh connect`

Gosto de trocar experiências sobre migrações na AWS, adoção de Terraform em ambientes existentes e automação de deploys.

**[LinkedIn](https://www.linkedin.com/in/leonardolinsvidal)** · **[E-mail](mailto:leonardolinsvv17@gmail.com)** · **[GitHub](https://github.com/iAmNotLins)**

---

<p align="center"><sub>Aprender. Automatizar. Evoluir.</sub></p>

</details>
