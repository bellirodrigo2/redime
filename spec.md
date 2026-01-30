Seria um app, onde existiria dois tipos de usuario, cliente e influencer


cliente, cria uma conta e cria projetos...onde ele cadastra um link para um site dele
o influencer cria uma conta, e busca projetos de clientes, querendo aumentar trafego de certos links, e se cadastra...ele recebe entao um link para nosso app....cada vez que esse clique acontece, nosso site registra no banco de dados, e redireciona para o site do cliente...podemos adicionar um sistema de aprovacao pelo cliente tbm

entao tera uma politica de remuneracao (definida pelo cliente, por projeto), onde o cliente pagara ao influencer....

OPCIONAL FUTURO:
o influencer tbm pode receber um hashtag customizado (se o cliente assim o quiser)
se o hash tag for gerado (de acordo com o projeto do cliente), nosso app vai rastrear posts com esse hashtag, para BI de links acessados vs engajamento do post, e pode haver remuneracao de acordo com views, likes, comentarios, etc
AQUI DEVE SE TER NOCAO DE QUE API DE PLATAFORMAS PODEM SER COMPLEXAS E SE ALTERAM SEMPRE, PORTANTO NAO SERAO PARTE DO MVP

teremos um sistema de deteccao de fraudes e mal uso, e clientes podem ser bloqueados por isso (TALVEZ UMA METRICA POR INFLUENCER, pAra o client decidir)

tabela de cliente deve ter:


tabela de projects deve ter:
allowed list de geoip
links (1 ou n ?)
hashtag
politica de remuneracao
formas de pagamento
plataformas alvo (futuro: usar servico pago:OnSocial, EmbedSocial, Modash, Apify)


influencer deve ter
contas de plataformas usadas


tabela de plataformas ?

tabela de politica de pagamentos ?

tabela de formas de remuneracao ?

tabela de site_visits (particionada por project_id ? ou particionada por client, e index de project_id)

tabela de log de site_visit bloqueado (fraude, geoip not allowed, etc)

arquitetura:

Gerenciamento de contas e dashboard:
frontend: usar framework JS especializado em mobile
backend: serverless com auth especializado, bom para mobile e OAuth de plataformas

Engine de Redirect:
ver arquivo redirect_espec

Aggregadores:
ver arquivo agregacao.md

Remuneracao:
pix ? paypal /oque mais ? - precisa de arquivo especifico

integracao e outras espec de desenvolvimento e CI/CD:
precisa de arquivo especifico
