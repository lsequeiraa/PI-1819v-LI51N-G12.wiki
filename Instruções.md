Para o correto funcionamento do programa é necessário ter o ElasticSearch 7.x instalado e realizar os seguintes passos:

1. Clonar o repositório.
2. Correr `npm install` na pasta do projeto.
3. Correr `npm start` na pasta do projeto.
4. Iniciar Elasticsearch.
5. Se o Elasticsearch já contiver os indexes **yama** e **users**, apagar os mesmos.
6. Criar os indexes **yama** e **users** na base de dados (localização por defeito `http://localhost:9200/`) fazendo um PUT _request_.
```
PUT /yama
PUT /users
```
7. Correr `npm run yama` para iniciar o programa.

Depois de correr estes passo, o programa deverá encontra-se, por defeito, disponivel na página `http://localhost:3000/`.

8. (Opcional) Caso deseje colocar alguns dados na base de dados, ao correr o comando `npm run fill` dois utilizadores com duas playlists serão colocados. Os utilizadores e as suas passwords são os seguintes, respetivamente:
* User: PI **|** Pass: G12
* User: G12 **|** Pass: PI