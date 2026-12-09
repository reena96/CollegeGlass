# CollegeGlass

A website about **Google Glass**: what it is, its history, features, apps, news, pictures and videos. It also has user **registration**, **login** and a **review** form, handled by Java servlets that store data in a **MySQL** database.

Built in 2016 as a college web technologies project with HTML, CSS, JavaScript, Java servlets and MySQL.

## System design

```mermaid
flowchart LR
    Browser[Web browser]
    subgraph tomcat [Servlet container such as Apache Tomcat]
        Pages[Static pages: home, history, features, news, gallery and more]
        Reg[Registration servlet]
        Login[Login servlet]
        Review[Review servlet]
    end
    DB[(MySQL database vardhaman)]
    Browser -->|GET html pages| Pages
    Browser -->|POST registration form| Reg
    Browser -->|POST login form| Login
    Browser -->|POST review form| Review
    Reg -->|insert into registercsec| DB
    Login -->|select from registercsec| DB
    Review -->|insert into review| DB
```

- **Static pages.** Most of the site is plain HTML pages with shared styles (`slide.css`), a script (`script.js`) and images. Pages such as `home.html`, `history.html`, `features.html`, `news.html` and `gallery1.html` link to each other through a common menu.
- **Servlets.** `WEB-INF/web.xml` maps three servlets to the URLs `/Registration`, `/Login` and `/Review`. The forms in `registration.html`, `login.html` and `review.html` post to those URLs.
- **Database.** The servlets connect with JDBC to a MySQL database named `vardhaman` on `localhost:3306`, using the `com.mysql.jdbc.Driver` driver from `WEB-INF/lib/mysql-connector.jar`.

## How it works

```mermaid
sequenceDiagram
    actor User
    participant Site as HTML pages
    participant Servlet as Servlets
    participant DB as MySQL

    User->>Site: Fill in registration.html
    Site->>Servlet: POST Registration
    Servlet->>DB: insert into registercsec
    Servlet-->>User: Registered, link to login
    User->>Site: Fill in login.html
    Site->>Servlet: POST Login
    Servlet->>DB: select name and password from registercsec
    alt Match found
        Servlet-->>User: Welcome message
    else No match
        Servlet-->>User: Unregistered user, link to register
    end
    User->>Site: Write a review in review.html
    Site->>Servlet: POST Review
    Servlet->>DB: insert into review
    Servlet-->>User: Review submitted
```

1. **Registration** reads the form fields (full name, username, password, gender, mobile number, date of birth, email, address and the terms checkbox) and inserts them as one row of the `registercsec` table.
2. **Login** looks for a row in `registercsec` with the same username and password and prints a welcome or an error message.
3. **Review** inserts the review text into the `review` table.

## Files

| Path | What it is |
|---|---|
| `home.html` and the other `.html` files | The site's pages |
| `slide.css`, `script.js` | Shared styles and script |
| `*.jpg`, `*.png` | Images used by the pages |
| `registration.html`, `login.html`, `review.html` | Pages with the forms the servlets handle |
| `WEB-INF/web.xml` | Servlet names and URL mappings |
| `WEB-INF/classes/` | Compiled servlets: `Registration.class`, `Login.class`, `Review.class` (Java 8). The `.java` source files aren't in the repo. |
| `WEB-INF/lib/` | `servlet-api.jar` and `jsp-api.jar` (Servlet 3.0), and `mysql-connector.jar` (MySQL JDBC driver) |

## Building and running

### Requirements

- **Java 8** or later.
- A servlet container that uses the `javax.servlet` package, such as **Apache Tomcat 7, 8 or 9**. Tomcat 10 and later use `jakarta.servlet` and can't run these servlets.
- **MySQL 5.x** (or MariaDB), because the bundled MySQL driver is old. See "If it doesn't work" for MySQL 8.

### Set up the database

The servlets connect as user `root` with password `system`. Create the database and tables with matching columns:

```sql
CREATE DATABASE vardhaman;
USE vardhaman;

CREATE TABLE registercsec (
    yourname  VARCHAR(100),
    name      VARCHAR(50),
    password  VARCHAR(50),
    password2 VARCHAR(50),
    gender    VARCHAR(10),
    mobileno  BIGINT,
    day       VARCHAR(2),
    month     VARCHAR(10),
    year      VARCHAR(4),
    emailid   VARCHAR(100),
    address   VARCHAR(255),
    agreed    VARCHAR(10)
);

CREATE TABLE review (
    description TEXT
);
```

The column order matches the order the `Registration` servlet inserts values in. If your MySQL `root` password isn't `system`, the servlets have to be recompiled with yours, and that needs their source code.

### Deploy to Tomcat

1. Clone the repo:
   ```bash
   git clone https://github.com/reena96/CollegeGlass.git
   ```
2. Copy the repository folder into Tomcat's `webapps` folder and rename it `collegeglass`. Leave out the `.git` folder.
   ```bash
   rsync -a --exclude .git CollegeGlass/ $CATALINA_HOME/webapps/collegeglass/
   ```
3. Start MySQL, then start Tomcat:
   ```bash
   $CATALINA_HOME/bin/startup.sh      # on Windows: startup.bat
   ```
4. Open [http://localhost:8080/collegeglass/home.html](http://localhost:8080/collegeglass/home.html).

The content pages also open directly from disk in a browser. Only registration, login and reviews need Tomcat and MySQL.

### Using it

1. Browse the pages through the menu.
2. Open **registration.html**, fill in the form and submit it.
3. Open **login.html** and sign in with the username and password you registered.
4. Open **review.html**, write a review and submit it.

### If it doesn't work

- **404 on `/Login`, `/Registration` or `/Review`:** the folder isn't deployed as a web app. Check that `WEB-INF/web.xml` sits at `webapps/collegeglass/WEB-INF/web.xml`.
- **`ClassNotFoundException: com.mysql.jdbc.Driver`:** `mysql-connector.jar` isn't in `WEB-INF/lib`, or the app was deployed without the `WEB-INF` folder.
- **Connection or authentication errors with MySQL 8:** the bundled driver predates MySQL 8. Use MySQL 5.7 or MariaDB, or replace `mysql-connector.jar` with a newer Connector/J 5.1 jar.
- **Unregistered-user page links to a missing `Form.html`:** use `registration.html` to register instead.
- **Some pages link to `file:///C:/Users/...`:** a few pages, such as `navigation.html`, still have links to the original computer's files. Open the matching page from the repository folder instead.
