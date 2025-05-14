# Welcome to the dev2dev wiki!
Dev2Dev is a project that allows developers to share articles via RSS feeds.

Find all the documentation on the project design here.
>This wiki is currently being written, please feel free to contribute to it. ;)

## Use Case Diagram
<img src="https://github.com/user-attachments/assets/4981b7f4-5e3f-4804-b15b-77004af2355d" alt="use case avril" width="900">

------

## MCD
<img src="https://github.com/user-attachments/assets/40413e2e-88e8-44db-b57c-4e8894b7ac6f" alt="mcd mai" width="900">

## MLD-R
<img src="https://github.com/user-attachments/assets/dfaf6b12-6a83-4658-9aa5-018605662679" alt="mld mai" width="900">

## MPD
```sql
CREATE TABLE t_notification_types(
   type_name VARCHAR(50),
   PRIMARY KEY(type_name)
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

CREATE TABLE t_providers(
   rss_link VARCHAR(2300),
   title VARCHAR(200) NOT NULL,
   description VARCHAR(1000) NOT NULL,
   last_date_updated DATETIME,
   PRIMARY KEY(rss_link),
   UNIQUE(title)
);

CREATE TABLE t_roles(
   name VARCHAR(10),
   role_default VARBINARY(50),
   username VARCHAR(255) NOT NULL,
   PRIMARY KEY(name),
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

```

#### DML script
Please, consult our read me to init `dev2dev` for better conditions.
> [readme](https://github.com/Deblak/dev2dev/blob/dev/README.md)

------
