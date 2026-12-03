# Desafio de Ciberseguranca 2 da DIO

Repositório contendo a solução do desafio 2 de Cibersegurança da DIO

## Contexto

O desafio proposto é, com auxilio do ambiente isolado em uma VM com o Kali Linux ou Windows, desenvolver um dois tipos de Malwares.

O intuito do desafio é fazer com que o estudante tenha maior compreensão sobre os perigos que envolvem a tecnologia e na forma como brechas podem ser exploradas para a exfiltração de dados importante ou sigilosos. 

Além disso, o desafio visa desenvolver visão crítica do aluno para que o mesmo possa orientar pessoas e se defender quanto aos perigos apresentados.

## Ferramentas ou linguagens de programação utilizadas

- Python 3.15:
  - Bibliotecas:
    - [cryptography (Fernet)](https://cryptography.io/en/latest/);
    - [Pynput](https://pypi.org/project/pynput/);
	- [Smtplib](https://docs.python.org/3/library/smtplib.html);
	- [email](https://docs.python.org/3/library/email.html#module-email);
	- [threading, Timer](https://docs.python.org/3/library/threading.html#threading.Timer);
	- [os](https://docs.python.org/3/library/os.html);
- [Mailtrap](https://mailtrap.io/);

## Técnicas usadas

- Programação;
- Exfiltração de dados;

# Resultados

Pude obter êxito no desenvolvimento do desafio proposto e com isso, compreender que com algumas linhas de código e lógica de programação, uma pessoa pode desenvolver algo potencialmente danoso para empresas e pessoas físicas. Inclusive, foi possível observar que os próprios Copilotos de IA, sugeriram código diretamente na IDE que permitem a criação de um malware, principalmente no quesito de desenvolvimento Keylogger.

Na entrega deste desafio, o fato de geração automática de código estará elucidado pelo comentário dentro do próprio script, mas apresentado em imagens no diretório `images` que também elucidam a efetivade do desenvolvimento.

Durante a produção, pude considerar impactos (citados abaixo) que tais técnicas podem causar, como:

- Psicológicos;
- Financeiros ou monetários;
- Perda de informações preciosas ou sigilosas;

## Ransomware

É um malware que tem como objetivo principal criptografar ou ocultar dados de um arquivo inicialmente legível pelo usuário, com intuito de ganho financeiro da parte do atacante.

Conforme orientações da instrutora, embora seja dito que após os pagamentos comprovados da parte da vítima, não há garantias de que o atacante fornecerá ou concederá acesso novamente aos dados criptogrados.

### Observações

Foi possível perceber que o poder do Ransomware está em fazer com que o dono de arquivos perca acesso ou tenha sua leitura/visualização inviabilizada por meio do uso de uma criptografia (com uma chave que só o atacante possui), que isso pode inclusive ser realizado em segundos e em poucos passos.

No caso de exemplo construído em aula, a chave é gerada em um arquivo texto junto do malware, porém nos dias de hoje, os malfeitores ou criminosos, utilizam estratégias mais robustas, como por exemplo gerar uma chave e a enviar por email para si mesmo ou através de outro recurso que não deixe rastros.

Ainda, como parte da técnica, aproveitam-se das emoções humanas como o medo, para que a vítima não consiga realizar o raciocínio da melhor forma e com isso, induzindo a mesma a realizar atitudes inclusive mais prejudiciais em alguns casos. De início, tal ação induz a vítima a realizar o pagamento de recursos monetário solicitado pelo atacante sem considerar se realmente o acesso aos arquivos será retomado.

Por fim, mas não menos importante, o próprio criminoso/atacante pensa não só no ataque à vítima, mas também em si mesmo e em como manter o sigilo e controle da situação que o favorece, o que exige uma certa expertise ou ao menos conhecimento de técnicas como engenharia social. Nota-se também, que no malware desenvolvido, o núcleo ou a parte principal da lógica do ataque, a criptografia, é inclusive terceirizada por uma biblioteca que deixa tudo "pronto" para aplicação - um adendo aqui é que cabe salientar que a biblioteca não é inerentemente maliciosa, mas sim o seu uso dessa forma.

### Medidas de segurança possíveis

- Possuir um antivírus instalado e atualizado com frequência;
- Backup dos arquivos em local distinto (protegido por senha);
- Se estritamente necessário abrir um programa duvidoso ou não confiável, realizar em ambiente isolado, como em uma máquina virtual por exemplo;

## KeyLogger

Este tipo de malware tem como objetivo a extração de dados e informações potencialmente prejudiciais de sua vítima, tanto em âmbitos pessoais como empresariais.

Seu funcionamento é por meio de um programa ou script, que pode ou não ficar totalmente invisível ao usuário - como vimos por meio do uso de scripts python com a extensão .pyw - que realiza a captura em tempo real das teclas pressionadas em um teclado do usuário/vítima e salva os valores obtidos em um arquivo de texto ou as envia diretamente via rede, e-mail ou outro recurso online.

Para a construção deste tipo de malware, cabe ao indivíduo com o objetivo de exfiltrar dados, realizar a ponderação de como será o seu funcionamento, pensando em pontos como:

- adiciono um tempo de atraso na captura das informações ou no seu envio para mim?
- o arquivo será gravado de forma sequencial?
- passo a armazenar tudo que é digitado ou inicio a captura a partir da detecção de uma palavra/trecho específico?

### Observações

Este malware, embora diferente do Ransomware, também pode causar um grande estrago para uma vítima, pois conforme pude comprovar por parte prática utilizando o envio por e-mail das informações, depois que o indivíduo malicioso obtém as informações, ele pode utilizá-las como bem entender.

Dito isso, a depender da índole do atacante, o mesmo pode utilizar a informação para extorsão, prejudicar a reputação da vítima, acessar contas bancárias e posteriormente roubo de recursos financeiros e assim por diante, ou seja, é um tipo de malware que possibilita ao atacante escalar os impactos na medida que sua criatividade a permitir.

Foi possível, por meio da prática, perceber que a criação de um script desse tipo é fácil e realmente com poucas linhas ou até mesmo o autocompletar de código de um Copiloto de IA, permite à qualquer pessoa realizar. Este fato, elucida que nem sempre se precisa ter um conhecimento de programação e que a partir disso, as fontes de ataque podem acabar se exponenciando à medida que pessoas com má-intenção tomam ciência de tal prática.

Cabe salientar, que na prática desenvolvida utilizamos a biblioteca Pynput, mas assim como no caso do Ransomware, ela não é inerentemente maliciosa ou com fins maliciosos, mas inicialmente serviu/serve para automação de tarefas e realização de testes em interface, ou seja, reforça que o que importa não é o poder em si da ferramenta, mas como ela será utilizada.

Por fim, há ponderações que o criador do malware pode realizar a respeito de seu funcionamento, o que pode por sua vez, potencializar ou não o poder do keylogger. E após essa construção e aprendizado proporcionado pelo desafio, posso dizer com convicção que já posso me proteger melhor desse malware e também posso orientar a proteção com maior qualidade e confiança às pessoas ao meu redor. Além disso, compreendo com maior precisão e amplitude o funcionamento do Keylogger.

### Medidas de segurança possíveis

- Antivírus atualizado com frequência;
- Não clicar/instalar programas de fontes desconhecidas ou duvidosas;
- Orientação e compartilhamento de orientação sobre acessos em sites potencialmente perigosos ou cliques em links, instalações de programas;
- Firewall bem configurado;
- Monitoramento de rede;

# Autor

- [Alexsander de A. Oliveira](https://github.com/Alexz96)
