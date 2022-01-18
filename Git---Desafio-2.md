# Git remoto

## Objetivo
Aprender o básico de versionamento de código em um repositório remoto.
***
## O  que fazer
- Criar um repositório no Gitlab. 
- Copiar o repositório para a máquina local. 
- Localmente criar as branchs (conforme regra abaixo). 
- Criar 3 arquivos e simular criação de uma branch feature/..., passando pelas branchs. 
- Simular um erro usando uma branch hotfix/... . 
- Criar um novo arquivo e simular a criação de uma nova feature, passando por todas as branchs.

***

## Padrões para branches
O padrão integrado com a AWS, as branches funcionam da seguinte maneira:
- feature/... para criação de uma funcionalidade
- hotfix/... para correção de um problema
- develop para implantação no ambiente de Desenvolvimento 
- master para implantação de Homologação e Produção.    


Para subir a aplicação no ambiente de desenvolvimento é necessário realizar o Merge Request entre a sua branch e a de develop e para subir em homologação e Produção é necessário realizar o Merge Request da branch develop (de desenvolvimento) para master.

Nunca realize um Merge Request da sua branch para a master (de homologação e produção) dado que o ambiente de desenvolvimento irá ficar desigual comparado aos outros. 

Para outras funcionalidades como Gateway ou para aplicações do PaaS e IaaS, há branches com outros padrões para serem seguidas.
