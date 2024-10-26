# Sumário

1. [Arquitetura](#arquitetura)
2. [Modelagem de Dados](#modelagem-de-dados)
   - [Água](#água)
   - [Energia](#energia)
3. [Divisão de Repositórios](#divisão-de-repositórios)
   - [Tecsus-Banco](#tecsus---banco-de-dados)
   - [Tecsus-ETL](#tecsus---etl)
     - [SonarCloud-ETL](#sonarcloud-etl)
   - [Tecsus-Front](#tecsus---front)
     - [SonarCloud-Front](#sonarcloud-front)
4. [DevOps](#devops)
   - [Branch e Rastreabilidade](#branch-e-rastreabilidade)
   - [Testes](#testes)
     - [Teste Unitário](#teste-unitário)
     - [Teste de Integração](#teste-de-integração)
   - [Deploy](#deploy)
   - [CI](#ci)
5. [Requisitos](#requisitos)
5. [Rastreabilidade](#rastreabilidade)
---

<div align="center">

# Arquitetura

</div>

![ETL](https://github.com/B1nary-Devs/Tecsus/assets/102266928/9bbb5890-e82f-4aec-a1fd-65fe0ed6fca9)

---
<div align="center">

# Modelagem de dados

</div>

## Água

<details>

<summary> Visualizar </summary>

<div align="center">

<img src="https://github.com/B1nary-Devs/Tecsus-BD/blob/3a6b58492c80550e0255ef6da893d9abcf1e43d2/sql/diagrama%20atual%20conta%20agua.png?raw=true" width="500" height="1000">

</div>

</details>

## Energia

<details>

<summary> Visualizar </summary>

<div align="center">

<img src="https://github.com/B1nary-Devs/Tecsus-BD/blob/3a6b58492c80550e0255ef6da893d9abcf1e43d2/sql/diagrama%20conta%20energia.png?raw=true" width="500" height="1000">

</div>

</details>

---
<div align="center">

# Divisão de Repositórios

</div>

## Tecsus - Banco de dados

<div align="justify">

O repositório do banco de dados foi criado para que fique armazenado os scripts do banco de dados. Além dos scripts, também contém o docker e as instruções de como utiliza-lo.

</div>

## Tecsus - ETL

<div align="justify">

O repositório Tecsus-ETL foi criado para separar o código do backend do ETL, já que estamos usando Python para o ETL devido à necessidade de tratamento de dados.

Dentro do repositório Tecsus-ETL, você encontrará duas branches principais: "main" e "dev".

A branch "main" tem como objetivo disponibilizar todo o código estável do projeto. Enquanto isso, a branch "dev" é usada para integrar as demais branches de tarefas, que são criadas para cada nova atividade e fechadas após sua conclusão.

</div>

### SONARCLOUD ETL

<div align="justify">

<details>

<summary> Visualizar SonarCloud </summary>

<div align="center">

![Visão Geral ETL](https://github.com/B1nary-Devs/Tecsus/assets/102266928/edb99a95-ad63-42f6-9b4f-918b09078fec)

![Correções](https://github.com/B1nary-Devs/Tecsus/assets/102266928/5bcea552-d348-4b38-bca0-c5c98ff3fce7)

![Correções](https://github.com/B1nary-Devs/Tecsus/assets/102266928/0cb9cc3a-057c-4d77-8eeb-9fd4cee0416d)

</div>

</div>

</details>

## Tecsus - Front

<div align="justify">

O repositório Tecsus-Front foi criado para separar o código front-end dos demais repositórios. 

Dentro do repositório Tecsus-Front, você encontrará duas branches principais: "main" e "dev".

A branch "main" tem como objetivo disponibilizar todo o código estável do projeto. Enquanto isso, a branch "dev" é usada para integrar as demais branches de tarefas, que são criadas para cada nova atividade e fechadas após sua conclusão.

</div>

### SONARCLOUD FRONT

<div align="justify">

<details>

<summary> Visualizar SonarCloud </summary>

<div align="center">

![Visão Geral Front](https://github.com/B1nary-Devs/Tecsus/assets/102266928/6d814207-5dcf-400c-b5c0-8f5c7e78676c)

![Correções](https://github.com/B1nary-Devs/Tecsus/assets/102266928/e8f242be-6eff-4063-9eac-5badbca3da48)

</div>

</div>

</details>

</div>

---

<div align="center">

# DevOps

</div>

## Branch e Rastreabilidade

<div align="center">

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/69f2b8f2-5b1d-4ddb-9809-9a48b4397623" width="700" height="500">

#### Branch deve conter o nome respectivo à sua task, por exemplo: BT-70 

</div>

### Como vai funcionar o processo para merge?

<div align="center">

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/cf0f8480-64dc-419e-965d-0597a0afec92" width="650" height="600">

</div>

### Padrão de commit

<div align="justify">

* Os commits deverão ser feitos de forma padronizada, sendo: [o que foi feito, tipo feat, fix,] - [atividade, tipo BT-70] - [descrição, tipo "desenvolvimento da tela de login"]

</div>

### Estrutura de commits

<div align="justify">

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> feat- </b> tipo feat tem como objetivo indicar que o trecho de código está incluindo um <b>novo recurso </b>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> fix - </b> tipo fix tem como objetivo indicar que o trecho de código está <b>solucionando um problema (bug, por exemplo) </b>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> hotfix - </b> tipo hotfix tem como objetivo solucionar um problema crítico que, se não solucionado, põe em risco o projeto. </b>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"><b> docs - </b> tipo docs tem como obejtivo indicar que teve <b> mudanças na documentação (Readme, por exemplo) </b>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> ci - </b> tipo ci tem como objetivo indicar mudanças/criação relacionadas a <b> integração contínua </b>

</div>

### Para quem devo solicitar?

<div align="center">

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/7b28567c-4669-4dc4-837e-cc2952abb840" width="450" height="200">

</div>

### Legenda

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/e3217973-b62e-4d3c-8715-54af656f45f8" width="40" height="20"> <b> Deve ser feito o PR - </b> <i> se houver mais de 1 com essas cores, escolher entre um ou outro </i>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/c7b7cb4c-d8b7-4ff4-a093-9d34f71b7c14" width="40" height="20"> <b> Deve ser feito o PR - </b> <i> somente se necessário </i>

### PR voltou, como prosseguir?

<div align="justify">

Quando um PR for recusado, deve ser retornado ao responsável pelo desenvolvimento, isso porquê:
1. O responsável pelo desenvolvimento possui mais afinidade com as regras daquela atividade, bem como a forma como foi realizado
2. O responsável sabe que, se não fizer a primeira vez bem feito, corre o risco de voltar a atividade e ele ter que refazer novamente =]

A atividade deverá ser analisada junto ao SM/PO para que seja verificado a prioridade daquela atividade específica, isso porque pode acontecer de ter voltado uma atividade que na sprint anterior - por exemplo - fosse uma atividade de baixa prioridade e aquele desenvolvedor estar com uma atividade de prioridade alta. Caso isso ocorra, a correção daquela atividade deverá ser alinhada quando ocorrerá.

</div>

### Rastreabilidades

<div align="justify">

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> Ao criar uma atividade no JIRA, deve ser criado com[numero_requisito - Nome atividade]
> <b> Exemplo:</b><i> RN3 - Gerar alerta de consumo acima da media </i>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> Após o recebimento de uma atividade, deve ser criado uma branch, essa branch terá o numero gerado pelo card no JIRA.
> <b> Exemplo:</b><i>BT-70 </i>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> Ao realizar o commit, deve ser colocado o tipo de desenvolvimento, o numero gerado pelo card no JIRA e a atividade.
> <b> Exemplo:</b><i> feat: BT-70 - Gerar alerta de consumo acima da média </i>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> Quando soliitado um PR, além da descrição do que foi desenvolvido, deve ser colocado junto ao commit o requisito.
> <b> Exemplo:</b><i> feat: BT-70 - RN3 - Gerar alerta de consumo acima da média  </i>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> Na aba "Wiki" do repositório principal, deve conter uma ligação clara entre requisito <> backlog produto <> backlog sprint, Podendo ser apresentado de forma conjunta os três itens.
> <b> Exemplo:</b><i> RN3 - Gerar Alerta de Consumo Acima da Média, atividade gerada na 4º Sprint, número do card BT-70 </i>

</div>

### Limpeza de branchs e tags

* Após o final de cada sprint, as branches de features são removidas para manter a estrutura do repositório limpa e organizada.

* Tags são utilizadas para marcar cada Sprint

***

## Testes

### Teste Unitário

### Fluxo de teste de unidade

<div align="center">

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/bbfeeab4-df90-4805-8ee1-aec69b259874" width="400"  height="300">

</div>

<div align="justify">

<p> Os testes de unidade devem ser realizados após a fase de codificação no ciclo de vida do desenvolvimento da task. Esses testes têm como objetivo identificar erros de codificação, problemas de qualidade do código e vulnerabilidades de segurança. Os próprios desenvolvedores responsáveis pela task devem realizar esses testes. Após concluir o desenvolvimento da task e realizar os testes de unidade, o desenvolvedor deve solicitar um Pull Request ao membro responsável pelo segmento. </p>

</div>

### Critérios de execução

<div align="justify">

1. Os testes devem ser realizados pelos próprios desenvolvedores atribuídos a task.

2. Os testes devem ser desenvolvidos após o desenvolvimento da task, visando testar se suas funcionalidades cumprem com os requisitos da regra de negócio.

3. Essencial manter os testes independentes uns dos outros, evitando que a falha em um teste, afete outros testes.

4. Acrescentar comentários no código de forma adequada que explique o propósito do teste e o raciocínio de sua implementação.

5. Utilizar a seguinte nomenclatura: nomeDoMetodo_EstadoDoTeste_Expect_ComportamentoEsperado():
> <b>Exemplo:</b> <i> isAdult_AgeGreaterThan18_Expect_ReturnTrue </i>

6. Manter a simplicidade nos testes de unidade, evitando torná-los complexos e excessivamente longos.

7. Levar em consideração possíveis comportamentos além do esperado por parte do usuário.

8. Os testes devem ser de rápida execução.

9. Utilizar apenas as ferramentas definidas nos escopo para desenvolvimento e execução de testes.

10. À medida que o código evolui, os testes de unidade devem ser atualizados para refletir essas mudanças. Isso garante que os testes permaneçam relevantes e eficazes.

11. Antes da abertura de Pull Request é aconselhável ao desenvolvedor a execução da ferramenta SonarCloud para medição da cobertura de código e identificar áreas que não estão sendo testadas adequadamente.

### Tecnologias

<b>Back-end</b>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/2f035981-8f94-4fcd-b5dd-08e63ab74109" width="100"  height="100">

A ferramenta utilizada para realizar os testes no back-end escolhida é o PyUnit, pois é de fácil sintaxe e enorme eficiência. 

<b>Front-end</b>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/ed2cea0a-8834-4716-8590-77712a237936" width="100">

O **Jest** é uma das ferramentas de testes mais utilizadas atualmente para JavaScript além de oferecer diversos recursos no desenvolvimento de seu sistema. 

<img width="100" height="100" alt="image" src="https://github.com/B1nary-Devs/Tecsus/assets/101594950/16f38664-ff08-4307-add9-210c1090da14">

O **React Testing Library*** é uma ferramenta excelente para realizar testes nos componentes react e pode ser combinado com **Jest**

### Exemplos

#### Back-end
1. Após a clonagem do projeto e instalação de dependências, o diretório responsável pelos testes estão localizados e devem ser desenvolvidos dentro do diretório de testes localizado na raiz do projeto.

<img width="180" alt="image" src="https://github.com/B1nary-Devs/Tecsus/assets/101594950/05ef33d4-51e3-48fb-8005-63d15be16544">

2. A estruturação deve seguir o seguinte padrão:
- Os testes devem ser separados de acordo com a localização do arquivo.
- Para cada teste, deve ser criado um diretório com o mesmo nome do **script+ _test_** onde as funções estão localizadas.

![image](https://github.com/B1nary-Devs/Tecsus/assets/101594950/8b9731ba-17f8-4fac-a8ff-6a977ba5598a)

3. Desenvolvimento de um caso de teste

> Os testes devem seguir os critérios de execução mencionados anteriormente.

~~~~python

# O TESTE A SEGUIR VALIDARÁ A FUNCIONALIDADE DE SOMA DE VALORES INTEIROS

# REFERENCIANDO A CLASSE ONDE A FUNÇÃO ORIGINAL ESTÁ ALOCADA
class TestCalculadoraAdicao(unittest.TestCase):

    # FUNÇÃO DE VALIDAÇÃO DE SOMA
    def test_calculadoraAdicao_SomaDeDoisNumerosPositivos_Expect_3(self):
        self.assertEqual(calculadora_adicao(1, 2), 3)
~~~~

#### Front-end

1. Após a clonagem do projeto e instalação de dependências, o diretório responsável pelos testes estão localizados e devem ser desenvolvidos dentro do diretório de testes localizado na raiz do projeto.

<img width="180" alt="image" src="https://github.com/B1nary-Devs/Tecsus/assets/101594950/3730509e-bc7f-4bba-9ad9-14b693d88247">

2. A estruturação deve seguir o seguinte padrão:
- Os testes devem ser separados por tipo de componentes (Pages, Components, Slices e etc).
- Para cada teste, deve ser criado um diretório com o mesmo nome do **componente + _test**

<img width="180" alt="image" src="https://github.com/B1nary-Devs/Tecsus/assets/101594950/aaadd978-b62c-45d8-9084-ee9f18fef0f2">

3. Desenvolvimento de um caso de teste

> Os testes devem seguir os critérios de execução mencionados anteriormente

~~~~javascript
// SUITE A SEGUIR IRÁ PERCORRER A COLEÇÃO DE TESTES UNITÁRIOS PERTENCENTES A PÁGINA DE AUTENTICAÇÃO
describe('SUITE DE TESTES DA FUNCAO LOGIN', () => {

    beforeEach(() => {
        render(<Router><Login /></Router>);
    });

    it('isNull_fieldsNull_Expect_toastErrorFieldsNull', () => {

        // CAPTURANDO O BOTÃO
        const buttonLogin = screen.getByTestId('buttonLogin');

        // DISPARANDO A FUNÇÃO CLICK
        fireEvent.click(buttonLogin);

        // RETORNANDO TOAST COM MESSAGEM DE ALERTA
        expect(toast.error).toHaveBeenCalledWith('Preencha os campos vazios!');

    });
}
~~~~

***

### Teste de Integração

<div align="justify">

## <b> Regras </b>

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> Objetivo: </b> Verificar a comunicação correta das classes e funções entre si, para que o processo de teste de integração garanta que toda arquitetura seja testada a sua comunicação.

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> Responsáveis pelos Testes: </b>

* <b> Testes de Back-end: </b> Quando os testes envolverem apenas o back-end, a equipe de back-end sera encarregada de realizar os testes de integração. Isso assegura que os testes sejam direcionados e focados nas stacks do back.

* <b> Testes de Front-end: </b> Quando os testes envolverem apenas o Front-end, a equipe de Front-end sera encarregada de realizar os testes de integração. Isso assegura que os testes sejam direcionados e focados nas stacks do Front.

* <b> Testes que envolvem Front-end e Back-end: </b> Em situações onde a integração abrange o front-end e o back-end, os testes serão conduzidos de forma colaborativa entre as equipes de desenvolvimento de front-end e back-end. Essa colaboração é essencial para assegurar que todas as interfaces e pontos de integração entre as diferentes camadas do software funcionem conforme o esperado.

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> Sequência de Execução dos Testes: </b> Os testes de integração são agendados para ocorrer imediatamente após a conclusão dos testes unitários. Isso garante que cada componente individual funcione corretamente antes de testarmos suas interações.

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> Transição de Branches: </b> De forma crucial, os testes de integração serão executados antes da mesclagem (merge) das mudanças da branch de feature para a branch de desenvolvimento. Este passo é vital porque a branch de desenvolvimento representa nossa linha base para o desenvolvimento integrado, onde diferentes features são combinadas para formar um sistema mais coeso.

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> Início dos Testes de Integração no Ciclo do Projeto: </b>
Idealmente, os testes de integração devem ser iniciados o mais cedo possível no ciclo de desenvolvimento do projeto. Isso permite que os casos de teste sejam construídos com base nas regras de negócio definidas no início do projeto, garantindo que todas as funcionalidades sejam testadas em conformidade com os requisitos do negócio. Iniciar os testes cedo também ajuda a identificar e resolver problemas de integração mais rapidamente, o que pode economizar tempo e esforço significativos à medida que o projeto avança.

No entanto, na nossa realidade atual, os testes de integração começam apenas após a conclusão das funções relevantes. Isso ocorre porque não tínhamos conhecimentos de testes para implementa-los, então começamos a fazer a desenvolver antes dos testes. Embora isso possa atrasar o início dos testes em relação ao ideal, assegura que os testes serão realizados em um ambiente mais controlado e previsível, onde os componentes já estão funcionando conforme o esperado.

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/dda58577-3b25-46d9-99d4-e720cd617ec2" width="40"  height="10"> <b> Implementação Prática dos Testes: </b> Assim que as funções são completadas nas branches de feature, elas são preparadas para serem integradas à branch de desenvolvimento. Antes de realizar o merge, iniciamos imediatamente os testes(Unitario e posteriormente Integração) para garantir que as interações entre diferentes módulos e componentes funcionem sem falhas, respeitando as regras de negócio e os critérios de aceitação estabelecidos. Para facilitar e agilizar este processo, utilizamos ferramentas automatizadas de CI que executam uma série de testes de integração automaticamente assim que uma pull request da branch de feature para a branch de desenvolvimento é criada. Apenas após a aprovação nesses testes, o merge é realizado, garantindo que apenas código testado e estável seja integrado à branch de desenvolvimento. Este processo permite uma transição suave do desenvolvimento para a fase de teste, mantendo a qualidade e a integridade do software em todos os estágios do desenvolvimento.

No entanto, se uma falha nos testes for detectada pelo sistema de CI, o processo de integração da pull request é automaticamente interrompido. O desenvolvedor responsável pela pull request é notificado imediatamente sobre a falha e deve revisar e corrigir os problemas identificados antes de submeter novamente a pull request para os testes. Esse ciclo de revisão e re-teste continua até que a pull request passe por todos os testes de integração sem erros.

## Ferramentas

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> <b> Ferramentas e Automação: </b> Utilizaremos ferramentas de CI (Integração Contínua e Entrega Contínua) para automatizar o processo de mesclagem e teste. Isso inclui a execução automática de testes de unidades e de integração sempre que uma pull request para a branch de desenvolvimento é criada ou atualizada, assegurando que todos os testes sejam executados em um ambiente controlado e consistente.

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> <b> Técnicas de Teste de Integração: </b>

*  <b> Bottom-up: </b> No back-end, empregaremos a técnica Bottom-up, onde começaremos testando os componentes de nível mais baixo (como funções e classes individuais) e gradualmente integraremos e testaremos os módulos de nível superior. Isso é especialmente útil para garantir que as fundações do nosso back-end sejam sólidas antes de integrar com componentes de nível superior que dependem dessas funcionalidades.

![image](https://github.com/B1nary-Devs/Tecsus/assets/102266928/767efb2a-1e6c-4044-858e-5ceafc55ecee)


* <b> Top-down: </b> No front-end, empregaremos a técnica Top-down, onde os testes começam com os módulos de alto nível (como componentes de UI e fluxos de usuário) e progressivamente incluem os módulos de nível inferior. Esta abordagem é ideal para garantir que a experiência do usuário e as principais funcionalidades estejam funcionando conforme o esperado desde o início.

![image](https://github.com/B1nary-Devs/Tecsus/assets/102266928/150f7dbe-eb0b-4567-bda9-ac3ad16f8aa5)


<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/3f130bc6-e622-4947-96ba-926bf068843c" width="40"  height="10"> <b> Ferramentas de Teste:</b>

* <b> Back-end (Python): </b> Para o back-end, utilizaremos o PyUnit (também conhecido como unittest), que é o framework de teste unitário embutido do Python. Este framework oferece uma rica gama de ferramentas para criar testes de integração eficazes, permitindo a automação e a repetição fácil de testes.

* <b> Front-end (React): </b> Utilizaremos o Jest, uma ferramenta de testes amplamente reconhecida por sua compatibilidade com projetos React. Inspirado no JUnit, o Jest facilita para desenvolvedores familiarizados com essa abordagem a implementação de testes em JavaScript. Ele suporta tanto testes isolados quanto integrados de componentes React, o que é essencial para verificar a integração eficaz entre eles em nosso desenvolvimento.

</div>

***

## CI

## Branchs Feature

<div align="justify">

* Ao fazer commit dispara a pipeline do CI, ele realiza o build da aplicação junto com o teste unitario 
* Caso der erro no build ele retorna com o erro visivel na aba actions e tem que ser retornado ao desenvolvedor as alteraçoes que devem ser feitas 
* Caso der erro nos teste ele retorna com o erro visivel na aba actions e tem que ser retornado ao desenvolvedor as alteraçoes que devem ser feitas 

<b> Por que executar o build e o teste junto? </b>

* <b> Rápido feedback: </b> Ao executar o build e os testes unitários juntos, os desenvolvedores recebem um feedback imediato sobre a integridade do código. Isso permite que eles corrijam problemas rapidamente, antes que possam causar problemas maiores no código

<b> Integração contínua eficiente </b>

* <b> Economia de tempo e recursos: </b> Executar o build e os testes unitários juntos pode economizar tempo e recursos, pois não há necessidade de iniciar processos separados para cada etapa. Isso é especialmente importante em grandes projetos, onde o tempo de execução da pipeline pode ser significativo.

## Branchs Dev

* Após a solicitação de pull request os revisores analisam o código e os resultados da pipeline inicial.

* Aprovado o PR é acionado a pipeline para realizar o buld da aplicação, junto com os testes de integração. caso passe ele faz o merge automaticamente na branch dev.

* Caso der erro no build ele tem que ser retornado ao desenvolvedor as alteraçoes que devem ser feitas 
* Caso der erro no teste de integração ele tem que ser retornado ao desenvolvedor as alteraçoes que devem ser feitas 
<b> Quando um PR for recusado, deve ser retornado ao responsável pelo desenvolvimento, isso porquê: </b>

1. O responsável pelo desenvolvimento possui mais afinidade com as regras daquela atividade, bem como a forma como foi realizado
2. O responsável sabe que, se não fizer a primeira vez bem feito, corre o risco de voltar a atividade e ele ter que refazer novamente =]

A atividade deverá ser analisada junto ao SM/PO para que seja verificado a prioridade daquela atividade específica, isso porque pode acontecer de ter voltado uma atividade que na sprint anterior - por exemplo - fosse uma atividade de baixa prioridade e aquele desenvolvedor estar com uma atividade de prioridade alta. Caso isso ocorra, a correção daquela atividade deverá ser alinhada quando ocorrerá.

![image](https://github.com/B1nary-Devs/Tecsus/assets/102266928/59e6ec61-dbe0-4030-96ee-c262d1385a02)

## Branchs Main

Após a branch dev estiver tudo certo e todas as features desejadas forem inseridas é feito a solicitação de pull request para a branch main, os revisores analisam o código e os resultados da pipeline inicial.
Aprovado o PR é acionado a pipeline para realizar o build, caso passe ele  realiza o merge automaticamente na branch dev

<div align="center">

<img src="https://github.com/B1nary-Devs/Tecsus/assets/102266928/a5463524-16d1-4a8e-90d6-6577e7edc874" width="600"  height="100">

</div>

* Caso der erro no build ele tem que ser retornado ao desenvolvedor as alteraçoes que devem ser feitas 

* Caso der erro de build ou o pull request não for validado o Pr tem que ser retornado ao desenvolvedor as alteraçoes que devem ser feitas

<b> Por que o build na main? </b>

1. Garantia de qualidade contínua.

2. Entrega contínua, ou seja, ao realizar uma build para a branch principal, você está seguindo os princípios da entrega contínua, onde todas as alterações de código são integradas e testadas continuamente. Isso facilita a implantação regular e confiável de novas funcionalidades e correções de bugs.

2. Feedback imediato.


***
# Requisitos

## <b> RN1  - Extrair, Transformar e Carregar os dados. </b> <br>

<i> Precisamos implementar um processo de ETL para extrair, transformar e carregar dados, garantindo a qualidade e integridade das informações. </i> <br>

<b>Detalhamento: </b> <br>

Verificar e Desconsiderar Campos Vazios ou Inválidos: <br>

> Durante a extração e transformação, desconsiderar qualquer campo que esteja totalmente vazio ou contenha dados inválidos.  <br>

Consideração das Colunas Extra 3 e Extra 4 (CNPJs): <br>

> Se uma das colunas "extra 3" ou "extra 4" estiver preenchida e a outra vazia, utilizar a que estiver preenchida. <br>

> Caso ambas estejam preenchidas ou ambas vazias, seguir regras específicas de negócio ou desconsiderar o registro. <br>

Campos Vazios ou Inválidos em Arquivos de Contrato e Contas de Energia: <br>

> Verificar e desconsiderar campos vazios ou inválidos nesses arquivos durante a extração e transformação. <br>

Tratamento de Dados Duplicados: <br>

> Identificar e remover dados duplicados para evitar inconsistências e garantir a precisão das análises. <br>

## <b> RN2 - Relatório de consumo total de Água mensal, anual e média </b> <br>

<i> Precisamos criar um relatório de consumo de água, gerado a partir de um dashboard. </i> <br>

<b> Detalhamento: </b> <br>

Dashboard: <br>

> Ao passar o mouse sobre os elementos gráficos, exibir informações relacionadas de forma clara e compreensível, incluindo descrições.

Separação de Tipo de Consumidor: <br>

> Usar cores distintas para categorias de água e energia.

Gráfico de Barra para Consumo de Água e Esgoto: <br>

> Mostrar consumo de água e esgoto separadamente e também o consumo total.

> Além do consumo, exibir valores individuais e totais.

Relatório em PDF: <br>

> No conteúdo do PDF, deve conter as informações da empresa, consumo, valores e gráficos

> Ao selecionar a opção "baixar", deve ser gerado um PDF com os gráficos do dashboard.

## <b> RN3 - Relatório de consumo total de Energia mensal, anual e média </b> <br>

<i> Precisamos criar um relatório de consumo de energia, gerado a partir de um dashboard. </i> <br>

<b> Detalhamento </b> <br>

Dashboard:  <br>

> Ao passar o mouse sobre os elementos gráficos, exibir informações relacionadas de forma clara e compreensível, incluindo descrições.

Separação de Tipo de Consumidor: <br>

> Usar cores distintas para categorias de água, energia.

Gráfico Comparativo para Energia: <br>

> Incluir um gráfico comparativo mostrando o consumo de energia em horário de ponta e fora de ponta, para que seja possível análisar casos que não estão de acordo com o definido em contrato.

Relatório em PDF: <br>

> No conteúdo do PDF, deve conter as informações da empresa, consumo, valores e gráficos

> Ao selecionar a opção "baixar", deve ser gerado um PDF com os gráficos do dashboard.

## <b> RN4 - Geração de alertas de consumo acima da média (acima da média dos últimos 3 meses) </b> <br>

<i> Precisamos implementar a geração de alertas no sistema para consumos de água e energia que excedam a média dos últimos 3 meses. </i> <br>

<b> Detalhamento: </b>  <br>

Cálculo da Média de Consumo (Últimos 3 Meses): <br>

Água: <br>

> Calcular a média do consumo de água dos últimos 3 meses.

Energia: <br>

> Calcular a média do consumo de energia dos últimos 3 meses.

Emissão de Alertas: <br>

Água: <br>

> Se o consumo atual for maior que a média dos últimos 3 meses, emitir um alerta no sistema.

Energia: <br>

> Se o consumo atual for maior que a média dos últimos 3 meses, emitir um alerta no sistema.

Conteúdo do Alerta: <br>

> O alerta deve incluir:
> *  Nome da empresa
> *  Tipo de consumo (água ou energia)
> *  Quantidade de consumo acima da média

## <b> RN5 - Desenvolver e aplicar uma esteira de DevOps de acordo com a solução proposta <br>

<i> Precisamos desenvolver e aplicar uma esteira de DevOps para garantir a eficiência e qualidade no desenvolvimento e implantação da solução proposta. </i> <br>

<b> Detalhamento: </b> <br>

1. Branch e Rastreabilidade <br>
> Trabalhar com a estrutura de Branches e Rastreabilidade. <br>

2. Teste Unitário: <br>

> Trabalhar com a criação de Testes e execução do mesmo

3. Teste de Integração <br>

> Trabalhar com a criação de Testes e execução do mesmo

4. Deploy <br>

> Trabalhar com a automatização do Deploy e Rollback

5. Integração Contínua (CI) <br>

> Trabalhar com a configuração do CI

<b> Para que funcione como desejado, é importante que tenha-se:

* Estrutura de branches implementada com rastreabilidade clara.
* Testes unitários abrangentes desenvolvidos e executados automaticamente.
* Testes de integração desenvolvidos e executados em ambiente de teste.
* Pipeline de deploy automatizado configurado para todos os ambientes.
* Pipeline de CI configurado para integração e validação contínua do código.

***

# Rastreabilidade

# 2º Sprint

<b> RN1 </b> - Estudos de como implementar o update no front-end <br>

> Número do card BT-63

<b> RN1 </b> - Estudo dos arquivos de envio no front <br>

> Número do card BT-71

<b> RN1 </b> - Update de dados tratados no banco de dados para contas de agua <br>

> Número do card BT-12

<b> RN1 </b> - Update de dados tratados no banco de dados para contratos de agua <br>

> Número do card BT-13

<b> RN1 </b> - Update de dados tratados no banco de dados para contas de energia <br>

> Número do card BT-14

<b> RN1 </b> - Update de dados tratados no banco de dados para contrato de energia <br>

> Número do card BT-15

<b> RN1 </b> - Envio dos dados tratados da conta energia para o banco de dados <br>

> Número do card BT-10

<b> RN1 </b> - Envio dos dados tratados do contrato energia para o banco de dados <br>

> Número do card BT-11

<b> RN1 </b> - Leitura e tratamento dos dados da conta energia <br>

> Número do card BT-9

<b> RN1 </b> - Modificar o etl da agua para modelo estrela <br>

> Número do card BT-43

<b> RN1 </b> - Correções da transformação de dados <br>

> Número do card BT-41

<b> RN1 </b> - Leitura e tratamento dos dados de contrato de energia <br>

> Número do card BT-1

<b> RN1 </b> - Criação do banco de dados estrela para conta energia <br>

> Número do card BT-19

<b> RN1 </b> - Modelo conceitual Estrela para contas de energia <br>

> Número do card BT-18

<b> RN1 </b> - Criação do banco de dados estrela para conta agua <br>

> Número do card BT-17

<b> RN1 </b> - Modelo conceitual Estrela para contas de agua <br>

> Número do card BT-16

<b> RN1 </b> - Configuração do banco de dados mysql no docker <br>

> Número do card BT-16

<b> RN5 </b> - Montar estratégia de DevOps, para validação <br>

> Número do card BT-23

<b> RN2/RN3 </b> - Salvar o power bi dentro do repositório front-end <br>

> Número do card BT-39

<b> RN3 </b> - Montagem do grafico de linha de comparacao de horario de ponta e fora de ponta para energia <br>

> Número do card BT-25

<b> RN2 </b> - Alterar o consumo dos dados no power bi para o banco de dados <br>

> Número do card BT-37

<b> RN5 </b> - Pull request das branchs dev para master <br>

> Número do card BT-35

<b> RN5 </b> - Montagem do Readme <br>

> Número do card BT-34

# 3º Sprint

<b> RN1 </b> - Estudos de como implementar o update no back-end <br>

> Número do card BT-62

<b> RN1 </b> - Montagem do update da tabela fato da energia <br>

> Número do card BT-51

<b> RN1 </b> - Montagem do update das tabelas de dimensão da agua <br>

> Número do card BT-46

<b> RN1 </b> - Montagem do update da tabela fato da agua <br>

> Número do card BT-47

<b> RN1 </b> - Montagem do update das tabelas de dimensão da energia <br>

> Número do card BT-50

<b> RN1 </b> - Back end para arquivo de update <br>

> Número do card BT-69

<b> RN1 </b> - DevOps - CI <br>

> Número do card BT-52

<b> RN1 </b> - DevOps - Teste Integração <br>

> Número do card BT-56

<b> RN1 </b> - DevOps - Branch/Rastreabilidade <br>

> Número do card BT-54

<b> RN1 </b> - DevOps - Teste Unitario <br>

> Número do card BT-55

<b> RN1 </b> - Implementação Branch/Ratreabilidade <br>

> Número do card BT-66

<b> RN2/R23 </b> - Tela de update <br>

> Número do card BT-57

<b> RN2/R23 </b> - Atualizar Sidebar <br>

> Número do card BT-72

# 4º Sprint

<b> RN2/RN3 </b> - Montagem do design do relatório <br>

> Atividade gerada na 4º Sprint, número do card BT-75

<b> RN2/RN3 </b> - Desenvolvimento da Emissão do relatório <br>

> Atividade gerada na 4º Sprint, número do card BT-77 

<b> RN2/RN3 </b> - Desenvolvimento do botão de emissão de relatório <br>

> Atividade gerada na 4º Sprint, número do card BT-76 

<b> RN4 </b> - Alertas de consumo para água  <br>

> Atividade gerada na 4º Sprint, número do card BR-74 

<b> RN4 </b> - Alertas de consumo para energia <br>

>  Atividade gerada na 4º Sprint, número do carad BT-73 

<b> RN5 </b> - Desenvolver documentação <br>

> Atividade gerada na 4º Sprint, número do card BT-61

<b> RN5 </b> - Implementação deploy <br>

> Atividade gerada na 4º Sprint, número do card BR-65

<b> RN5 </b> - Implementação Branch e Rastreabilidade <br> 

> Atividade gerada na 4º Sprint, número do card BT-60 

<b> RN5 </b> - Implementação Teste integração <br>

> Atividade gerada na 4º Sprint, número do card BT-68 

<b> RN5 </b> - Implementação do CI  <br>

> Atividade gerada na 4º Sprint, número do card BT-64

<b> RN5 </b> - Implementação Teste Unitário  <br>

> Atividade gerada na 4º Sprint, número do card BT-67
