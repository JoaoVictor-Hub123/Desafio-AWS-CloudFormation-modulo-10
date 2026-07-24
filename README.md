# Desafio-AWS-CloudFormation-modulo-10

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![CloudFormation](https://img.shields.io/badge/AWS_CloudFormation-FF4F8B?style=for-the-badge&logo=amazon-aws&logoColor=white)

Este repositório documenta a prática do laboratório **Implementando Infraestrutura Automatizada com AWS CloudFormation**, parte do bootcamp da [DIO](https://www.dio.me/). O foco deste desafio foi aprofundar os conhecimentos em Infraestrutura como Código (IaC), automatizando e padronizando a criação de recursos na nuvem.

## Objetivos de Aprendizagem
- [x] Entender os benefícios da automação de infraestrutura na AWS.
- [x] Explorar os formatos de criação de modelos (YAML e JSON).
- [x] Diferenciar o AWS CloudFormation de outras ferramentas de mercado, como o HashiCorp Terraform.
- [x] Acessar o console e provisionar uma Stack de forma automatizada.

---

## Passo a Passo da Prática

### 1. Entendendo os Benefícios e Formatos
Antes do deploy, revisei a importância de tratar a infraestrutura como software. O CloudFormation permite utilizar **JSON** ou **YAML** para declarar os recursos. Durante a prática teórica, ficou claro que o YAML tende a ser mais legível e amigável para documentação devido à ausência de chaves e aspas excessivas em comparação ao JSON.

### 2. CloudFormation vs. Terraform
Um ponto alto da análise técnica foi compreender as diferenças entre as principais ferramentas de IaC:
* **AWS CloudFormation:** Solução nativa e gerenciada da própria AWS. É ideal para infraestruturas 100% focadas neste provedor e não possui custo adicional (paga-se apenas pelos recursos criados).
* **Terraform:** Ferramenta *cloud-agnostic* (multinuvem) da HashiCorp. Permite gerenciar recursos em diversos provedores (AWS, Azure, Google Cloud) utilizando uma linguagem própria chamada HCL (HashiCorp Configuration Language).

### 3. Automação e Deploy da Stack
- Acessei o console do **AWS CloudFormation**.
- Configurei o upload do modelo (template) fornecido para o laboratório.
- Defini os parâmetros necessários para a automação da infraestrutura.
- Iniciei a criação da Stack e acompanhei a aba de eventos, observando a orquestração automática das dependências sendo resolvidas pelo serviço até alcançar o status `CREATE_COMPLETE`.
