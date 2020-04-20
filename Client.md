# Welcome to Client wiki!

[**`client`**](packages/client/README.md): The React package that provides the UI/front-end for the project ([learn.codementoring.co](https://learn.codementoring.co))
---

## 📦 Installation and Setup
1. **Install Node.js.** Check the website for information on how to install
2. **Install [Yarn](https://yarnpkg.com/)** Check the website for information on how to install
3. **Clone the project.** Git clone the project to somewhere you want to work on
your local machine
4. **Install Postgres database.** This will be needed to run the project locally
5. **Setup database**
   1. Create a user on your new Postgres database
   2. Create a database called `code_mentoring_learning` in Postgres
   3. Create your local development settings file under: `packages/api/config/development.yml`
   4. Add the following to that file:
   ```yml
   db:
     username: USER YOU JUST CREATED IN POSTGRESS
     password: PASSWORD YOU USED
    ```

6. **Install dependencies**: Inside the *__root__* of the project, run `yarn` and wait for install
7. Setup is complete 🎉!

---

## 🏃🏿‍♂️ Running the project

### Client:
```
cd packages/client;
yarn dev
```
Once the API is running, open [http://localhost:8080](https://localhost:8080) to
load the front-end.

---
## 👏 Credits
This project is built and maintained by the community of [Code Mentoring](https://codementoring.co).

*Built by the people, for the people*