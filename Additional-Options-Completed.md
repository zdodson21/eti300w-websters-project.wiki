# Front-end Framework

## Directions
* Implement a front-end framework, such as React, Angular, Vue.js, etc.
* This is to be hosted on a cloud-based server (not local)

## Proof of Completion

### Implement a front-end framework, such as React, Angular, Vue.js, etc.

| Description | Images |
|-------------| ------ |
| Front-end framework implemented: [Vite](https://vite.dev/) + [Lit](https://lit.dev/) <br><br> Image is of package.json file in webapp files, showing `lit` as a dependency, and `vite` as a devDependency | ![image](https://github.com/user-attachments/assets/daed6d04-0d8d-47b3-833c-27ceba88812a)|

[Code for frontend framework usage can be seen here](https://github.com/zdodson21/eti300w-websters-project/blob/main/src/access-database.js)

### This is to be hosted on a cloud-based server (not local)

| Description | Images |
| ----------- | ------ |
| Screenshot of web application running in web browser via public URL (in Firefox) | ![image](https://github.com/user-attachments/assets/c11f8162-928b-4388-92a9-5f9114687752) |
| Screenshot of Vercel dashboard, showing web app information proving site is hosted on a cloud server | ![image](https://github.com/user-attachments/assets/c74b6104-9c94-4236-b33d-5f44982dd706) |

---

# Use of Git and GitHub

## Proof of Completion
* The files are on GitHub for cloud version control. **This GitHub repo is part of the proof that Git and GitHub was used.**
* Will add images adding & committing with Git, then pushing to GitHub, plus screenshot of GitHub repo, plus Vercel deploy command to show that GitHub is being used as a cloud service to hold the code, but include explanation that for security reasons we have to deploy to Vercel separately because of the .env files (which should not be public)

| Description | Images |
| ----------- | ------ |
| Git adding, commiting, and pushing to GitHub (this took place pretty early on in the project) | ![image](https://github.com/user-attachments/assets/07221bc5-503f-4687-be00-ef0ab0c00bb0) |
| GitHub Repo | ![image](https://github.com/user-attachments/assets/bb030275-ef00-479f-8a6a-2b32ff728a56) |


---

# Full Network Diagram of our Solution

## Proof of Completion


| Diagram Description | Diagram Image |
| ------------------- | ------------- |
| Development is completed on a local machine to develop the website. Version control is handled with git, and a GitHub cloud repository is utilized to maintain a cloud "backup" of the version control by using the `git push` command on the local machine. The local machine is also able to deploy the website to Vercel's web hosting servers using the `vercel deploy --prod` command. <br><br> When the end user uses the website, they unknowingly submit an SQL query with the data they provided, sent to a PostgreSQL server using Vercel's API and SQL sanitation (prevents SQL injection). The PostgreSQL server then is able to query the data selected, then provide a response to the end user's machine using JSON, which is interpreted by the code running on the end user machine to render it on the page in the form of HTML tables.| ![network-diagram drawio](https://github.com/user-attachments/assets/8155cb70-1eb7-426e-b712-328c484315f1)|

Note: If we wanted to go purely with a cloud solution, [GitHub Codespaces](https://github.com/features/codespaces) could be used instead of a local machine to manage code, however deployment to Vercel could be questionable unless the Vercel deployment is connected to the GitHub repository to automatically deploy changes.
| Description | Image |
| ----------- | ----- |
| Code running on a local machine using GitHub Codespaces. Codespaces also provides the option to use VSCode in the browser, which would be a fully remote solution | ![image](https://github.com/user-attachments/assets/af3dce30-26bc-4076-9481-461b3f7645a3) |
| Codespaces running in browser | ![image](https://github.com/user-attachments/assets/51844c96-e399-4013-ae64-6fa9b9a5374d) |


