Primeiro Passo: Inicialmente deve-ser entrar no Google Cloud Console e criar um SQL (escolher MySql). Esse MySql ira gerar um IP Publico e uma conexao no campo "Nome da conexao da instancia", o nome da conexao deve ser inserido no código python que fará a conexao. Ex. connection_name = "grounded-jetty-274514:us-central1:db-consumidor"

Segundo Passo: Criar a função no cloud functions. A função será criada em pyhton usando biblioteca sqlalchemy, na função haverá o caminho do banco de dados na cloud, login, senha, e o script em mysql. No arquivo requirements.txt deve-se incluir as bibliotecas a serem utilizadas, nesse caso são “SQLAlchemy==1.3.12” e “PyMySQL==0.9.3”

Terceiro Passo: Autorização IAM, em permissões do projeto incluir “Cliente do Cloud SQL”geralmente no projeto terminado com -compute@developer.gserviceaccount.com ou em @appspot.gserviceaccoiunt.com. Para editar basta clicar no lapis no canto direito depois em adicionar outro papel, nele procurar por Cliente do Cloud SQL(obs: pode ser necessário incluir também o Administrador do Cloud Scheduler)

Quarto Passo: Em IAM > Contas de serviço clicar em criar conta de serviço, incluir o nome da conta de serviço, descrição, clicar em criar, após a conta estiver criada clique em selecionar um papel 
coloque como administrador do cloud scheduler, nele o acesso ao scheduler será total, clique em continuar, será gerado em código exclusivo, que será usado quando for criado cloud scheduler

Quinto Passo: Criar Cloud Schedule. Clicar em Cloud Schedule > Criar Job - ao clicar em criar job, colocar o nome do scheduler > Descrição > Freqüência (a freqüência segue o format unix-cron. Por exemplo, a cada minuto: "* * * * *", a cada 3 horas: "0 */3 * * *" ou todas as segundas-feiras, às 9h: "0 9 * * 1") > Fuso Horário (Brazil - Sao Paulo) > Objetivo (HTTP) > URL (pode ser encontrada no Cloud Functions, clicando na função, clique em acionador, onde estiver escrito URL será a URL de acionamento) > Método (GET) > SHOW MORE para expandir > Cabeçalho de Auth (Acionador token do OIDC) > conta de serviço (é o código da conta de serviço gerado anteriormente, esse numero estará no campo Código Exclusivo em IAM > Contas de Servico > clique no serviço criado).

Após esses passos o job estará completo

