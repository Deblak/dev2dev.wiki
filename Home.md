# Welcome to the dev2dev wiki!
Dev2Dev is a project that allows developers to share articles via RSS feeds.

Find all the documentation on the project design here.
>This wiki is currently being written, please feel free to contribute to it. ;)

## Use Case Diagram
<img src="https://github.com/user-attachments/assets/4981b7f4-5e3f-4804-b15b-77004af2355d" alt="use case avril" width="900">

------

## MCD
<img width="1230" alt="Capture d’écran 2025-05-15 à 12 20 15" src="https://github.com/user-attachments/assets/7eff30ad-73a8-441f-991b-e6a54f87b2b3" />


## MLD-R
<img width="1238" alt="Capture d’écran 2025-05-15 à 12 20 54" src="https://github.com/user-attachments/assets/80cb94a0-2d17-4b21-b6bd-1a855eaaa03c" />

## MPD
```sql
CREATE TABLE t_roles(
   name VARCHAR(10),
   role_default VARBINARY(50),
   username VARCHAR(255) NOT NULL,
   PRIMARY KEY(name),
   FOREIGN KEY(username) REFERENCES t_accounts(username)
);

CREATE TABLE t_accounts(
   username VARCHAR(255),
   email_validate VARBINARY(50) NOT NULL,
   uuid_token VARCHAR(255),
   expiration_token DATETIME,
   password VARCHAR(72) NOT NULL,
   PRIMARY KEY(username)
);

CREATE TABLE t_verification_tokens(
   username VARCHAR(255),
   code_pin CHAR(4) NOT NULL,
   verification_exp DATETIME NOT NULL,
   PRIMARY KEY(username),
   FOREIGN KEY(username) REFERENCES t_accounts(username)
);

CREATE TABLE t_articles(
   rss_link VARCHAR(2300),
   link VARCHAR(50),
   image VARCHAR(50),
   description VARCHAR(50),
   published_date VARCHAR(50),
   title VARCHAR(50),
   PRIMARY KEY(rss_link, link),
   FOREIGN KEY(rss_link) REFERENCES t_providers(rss_link)
);

CREATE TABLE t_notification_types(
   type_name VARCHAR(50),
   PRIMARY KEY(type_name)
);

CREATE TABLE t_account_notification_type(
   type_name VARCHAR(50),
   username VARCHAR(255),
   PRIMARY KEY(type_name, username),
   FOREIGN KEY(type_name) REFERENCES t_notification_types(type_name),
   FOREIGN KEY(username) REFERENCES t_accounts(username)
);

CREATE TABLE t_articles_accounts(
   username VARCHAR(255),
   rss_link VARCHAR(2300),
   link VARCHAR(50),
   shared_at VARCHAR(50),
   PRIMARY KEY(username, rss_link, link),
   FOREIGN KEY(username) REFERENCES t_accounts(username),
   FOREIGN KEY(rss_link, link) REFERENCES t_articles(rss_link, link)
);

CREATE TABLE t_articles_read_by_accounts(
   username VARCHAR(255),
   rss_link VARCHAR(2300),
   PRIMARY KEY(username, rss_link, link),
   FOREIGN KEY(username) REFERENCES t_accounts(username),
   FOREIGN KEY(rss_link, link) REFERENCES t_articles(rss_link, link)
);
   

CREATE TABLE t_providers(
   rss_link VARCHAR(2300),
   title VARCHAR(200) NOT NULL,
   description VARCHAR(1000) NOT NULL,
   last_date_updated DATETIME,
   PRIMARY KEY(rss_link),
   UNIQUE(title)
);

```

#### DML script
Please, consult our read me to init `dev2dev` for better conditions.
> [readme](https://github.com/Deblak/dev2dev/blob/dev/README.md)

------

### Diagramme de classe
<img width="1230" alt="Capture d’écran 2025-05-15 à 12 20 15" src="https://github.com/user-attachments/assets/133a6c3d-a45b-42dc-8869-6ca2695accb3" />
