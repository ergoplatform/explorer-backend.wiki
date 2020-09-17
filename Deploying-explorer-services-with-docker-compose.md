1. Clone [explorer repo](https://github.com/ergoplatform/explorer-backend)
2. cd explorer-backend/
3. docker-compose build
4. Next, create some working directory and put your docker-compose.yaml into it (sample is attached)
5. In order to configure services you can either create .conf files for each one (samples can be found in modules/<service_name>/src/main/serources/application.conf) or write settings to environment vars (all the possible vars are referenced in default configs, prev link) and pass them to docker (this approach is used in the sample docker-compose file attached)
Don't forget to configure Nginx, Postgres, Redis in advance, manuals can be found on the official docker-hub pages of these projects
Finally, run `docker-compose up -d` in your working directory