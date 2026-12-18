# Desafio-de-Projeto-DIO
Simulando um Malware de captura de Dados Simples em Python e Aprendendo a se Proteger

Este laboratório tem como objetivo mostrar como funcionam os Malwares Ransoware e Keylogger, que tem como objetivo principal o roubo de dados.

#Softwares utilizados
VSCODE
Python

# Malware 1 - Ransoware

O Ransoware tem como principal caracterísitica a encriptação de arquivos do alvo;este arquivos uma vez encriptados só podem ser acessados pela chave que o atacante possui. O atacante por meio de extorsão, exige valores da vítima para que a chave seja entrugue e os arquivos devolvidos; porém muitos enganam as vitimas e continuam a pedir dinheiro mesmo com pagamentos anteriores.

Um Ransoware pode estar escondido em arquivos na web que aparentam ser de organizações legitimas, em E-mails e executáveis; cabe ao usuário e a equipe de cybersegurança tomarem os devidos cuidados para evitar a infecção. Cuidados esse que são:

1- Não baixar arquivos de fontes desconhecidas, sejam na web ou anexos em E-mail.
2- Manter Antivírus e Firewalls atualizados 
3- Certificar que os protocolos estão bem configurados e não possuem portas vulnéravies.

Estes são alguns cuidados que devemos tomar, seja profissionais da área ou não.

#Processo de criação

código

<img width="992" height="1026" alt="Captura de tela 2026-12-18 174538" src="https://github.com/user-attachments/assets/f2994342-6437-43e0-9147-bc37f415e7f6" />




## Malware 2- Keylogger
O segundo Malware explorado no curso foi o Keylogger; este Malware trabalha com a captura dos dados atráves da digitação do alvo; ou seja; uma vez o script dentro da maquina da vitima, tudo o que for digitado seja em softwares sejam eles na web ou no computador, será gravo em um arquivo txt.
Um agravante é a possibilidade desta informações serem enviadas por E-mail para o alvo, que utiliza um segundo script, também criado em Python, para receber dados de maneira continua.

#Criação

Como vimos com o Ransoware; o Keylogger também tem seu script em Python.
<img width="616" height="982" alt="Captura de tela 2026-12-18 180013" src="https://github.com/user-attachments/assets/5a807f4b-108a-4926-9f74-2a5619d753ba" />


Ativamos o código via terminal, e então começa a captura dos dados via teclado.
<img width="1606" height="837" alt="Captura de tela 2026-12-18 180501" src="https://github.com/user-attachments/assets/fa68d81b-5c59-4a00-abfc-bd2cbe038b77" />



os dados digitados, imediatamenta aparecem em um arquivo.txt criado pelo script.
<img width="1605" height="702" alt="Captura de tela 2026-12-18 180523" src="https://github.com/user-attachments/assets/16cd9783-a48f-4cc5-ba81-16a005d687f0" />



Vimos um pouco de como esse Malwares são criados; e seu poder destrutivo; seja o Ransoware com o roubo de dados e depois criptografia; seja o Keylogger com seu roubo de dados atráves da digitação do alvo. Todos devem ter cuidado com os sites que acessam e arquivos que baixam, pois até o mais inofensivo dos sites, pode ter um Malware com capacidades de roubar dados ou te espionar, que certamente seria uma dor de cabeça enorme.

Finalizo agradecendo a DIO por esse oportunidade de ingressar nessa nova área de cybersec, é tudo muito novo para mim, inclusive o GITHUB, mas com o tempo pego o jeito. Até o próximo reposiório.






