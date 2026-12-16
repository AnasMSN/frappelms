<div align="center" markdown="1">

<img src=".github/lms-logo.png" alt="Frappe Learning logo" width="80" height="80"/>
<h1>Frappe Learning</h1>

**Easy to use, open source, Learning Management System**

</div>


<div align="center">
	<img src=".github/hero.png?v=5" alt="Hero Image" width="72%" />
</div>
<br />
<div align="center">
	<a href="https://frappe.io/learning">Website</a>
	-
	<a href="https://docs.frappe.io/learning">Documentation</a>
</div>
<br />
<div align="center">
	<a href="https://github.com/frappe/lms/actions?query=branch%3Adevelop+event%3Aworkflow_dispatch"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffrappe%2Flms%2Fbranch-test-badges%2Fdevelop.json" alt="develop branch tests" /></a>
	<a href="https://github.com/frappe/lms/actions?query=branch%3Aversion-16-hotfix+event%3Aworkflow_dispatch"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffrappe%2Flms%2Fbranch-test-badges%2Fversion-16-hotfix.json" alt="version-16-hotfix branch tests" /></a>
	<a href="https://github.com/frappe/lms/actions?query=branch%3Aversion-16+event%3Aworkflow_dispatch"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffrappe%2Flms%2Fbranch-test-badges%2Fversion-16.json" alt="version-16 branch tests" /></a>
</div>

## 🚀 Quick start: run it on your computer

You only need **Docker**. Everything else (Python, Node, database) runs inside containers.

### 1. Install Docker

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and open it. Wait until it says Docker is running.

> **Tip:** in Docker Desktop → **Settings → Resources**, give Docker at least **4 GB of memory**. With less, the first build can fail.

### 2. Get the code

```bash
git clone git@github.com:AnasMSN/frappelms.git
cd frappelms/docker
```

### 3. Start it

```bash
docker compose up -d
```

- **First time:** takes about **10–20 minutes** (it downloads and builds everything). Watch progress with `docker compose logs -f frappe` and wait for a line like `Running on http://...:8000`. Press `Ctrl+C` to stop watching (the LMS keeps running).
- **After that:** it starts in a few seconds.

### 4. Open it

Go to **http://lms.localhost:8000/lms**

| Username | Password |
|---|---|
| `Administrator` | `admin` |

The first time you log in, finish the short setup wizard. It also creates a demo course you can explore.

> ⚠️ These login details are for local use only. Change the password before anyone else can reach the site.

### Everyday commands

Run these from the `docker` folder.

| What you want | Command |
|---|---|
| Start the LMS | `docker compose up -d` |
| Stop the LMS (your data is kept) | `docker compose down` |
| See what's happening / errors | `docker compose logs -f frappe` |
| Check it's running | `docker compose ps` |
| ❗ Wipe everything and start fresh | `docker compose down -v` |

Your courses, users and settings are saved in Docker volumes, so stopping and starting never loses them. Only `down -v` deletes them, and the next start then repeats the full first-time build.

### Troubleshooting

- **Page won't load right after starting:** on the first run the build is still going. Check `docker compose logs -f frappe`.
- **`port is already allocated`:** something else is using port 8000 or 9000. Stop it, or change the left-hand port numbers in `docker/docker-compose.yml` (for example `8080:8000`) and open that port instead.
- **Build stops with `Killed`:** Docker ran out of memory. Raise it to 4 GB or more (see step 1), then run `docker compose down -v` and `docker compose up -d`.
- **`lms.localhost` doesn't open:** try **http://localhost:8000/lms**.

For details on the Docker setup, see [docker-installation.md](docker-installation.md).

## Frappe Learning
Frappe Learning is an easy-to-use learning system that helps you bring structure to your content.

### Motivation
In 2021, we were looking for a Learning Management System to launch Mon.School for FOSS United. We checked out Moodle, but it didn’t feel right. The forms were unnecessarily lengthy and the UI was confusing. It shouldn't be this hard to create a course right? So I started making a learning system for Mon.School which soon became a product in itself. The aim is to have a simple platform that anyone can use to launch a course of their own and make knowledge sharing easier.

### Key Features

- **Structured Learning**: Design a course with a 3-level hierarchy, where your courses have chapters and you can group your lessons within these chapters. This ensures that the context of the lesson is set by the chapter.

- **Live Classes**: Group learners into batches based on courses and duration. You can then create Zoom live class for these batches right from the app. Learners get to see the list of live classes they have to take as a part of this batch.

- **Quizzes and Assignments**: Create quizzes where questions can have single-choice, multiple-choice options, or can be open ended. Instructors can also add assignments which learners can submit as PDF's or Documents.

- **Getting Certified**: Once a learner has completed the course or batch, you can grant them a certificate. The app provides an inbuilt certificate template. You can use this or else create a template of your own and use that instead.

<details>
<summary>View Screenshots</summary>


![Batch](.github/batch.png)
<div align="center">
	<sub>
		Create batches to group your learners
	</sub>
</div>
<br>


![Quiz](.github/quiz.png)
<div align="center">
	<sub>
		Evaluate their knowledge by quizzes
	</sub>
</div>
<br>


![Cerficicate](.github/certificate.png)
<div align="center">
	<sub>
		Autenticate their work with certification
	</sub>
</div>
</details>


### Under the Hood

- [**Frappe Framework**](https://github.com/frappe/frappe): A full-stack web application framework.

- [**Frappe UI**](https://github.com/frappe/frappe-ui): A Vue-based UI library, to provide a modern user interface.

### Compatibility

| Learning branch | Stability | Frappe branch |
| :-------------- | :-------- | :------------ |
| version-15      | stable    | version-15    |
| version-16      | stable    | version-16    |
| develop         | unstable  | develop       |

`main` stopped at v2.69 and gets no more updates. Move to `version-15` or `version-16`, the one that matches your Frappe version.

## Production Setup

### Managed Hosting

You can try [Frappe Cloud](https://frappecloud.com), a simple, user-friendly and sophisticated [open-source](https://github.com/frappe/press) platform to host Frappe applications with peace of mind.

It takes care of installation, setup, upgrades, monitoring, maintenance and support of your Frappe deployments. It is a fully featured developer platform with an ability to manage and control multiple Frappe deployments.

<div>
	<a href="https://dashboard.frappe.io/dashboard/signup?product=lms" target="_blank">
		<picture>
			<source media="(prefers-color-scheme: dark)" srcset="https://frappe.io/files/try-on-fc-white.png">
			<img src="https://frappe.io/files/try-on-fc-black.png" alt="Try on Frappe Cloud" height="28" />
		</picture>
	</a>
</div>

### Self Hosting

Follow these steps to set up Frappe Learning in production:

**Step 1**: Download the easy install script

```bash
wget https://frappe.io/easy-install.py
```

**Step 2**: Run the deployment command

```bash
python3 ./easy-install.py deploy \
    --project=learning_prod_setup \
    --email=your_email.example.com \
    --image=ghcr.io/frappe/lms \
    --version=stable \
    --app=lms \
    --sitename subdomain.domain.tld
```

Replace the following parameters with your values:
- `your_email.example.com`: Your email address
- `subdomain.domain.tld`: Your domain name where Learning will be hosted

The script will set up a production-ready instance of Frappe Learning with all the necessary configurations in about 5 minutes.

**Note:** To avoid a `404 Page Not Found` error:
- If hosting on a **public server**, make sure your DNS **A record** points to your server's IP.
- If hosting **locally**, map your domain to `127.0.0.1` in your `/etc/hosts` file:

## Development Setup

### Docker

You need Docker, docker-compose and git setup on your machine. Refer [Docker documentation](https://docs.docker.com/). After that, follow below steps:

**Step 1**: Setup folder and download the required files

    mkdir frappe-learning
    cd frappe-learning

    # Download the docker-compose file
    wget -O docker-compose.yml https://raw.githubusercontent.com/frappe/lms/develop/docker/docker-compose.yml

    # Download the setup script
    wget -O init.sh https://raw.githubusercontent.com/frappe/lms/develop/docker/init.sh

**Step 2**: Run the container and daemonize it

    docker compose up -d

**Step 3**: The site [http://lms.localhost:8000/lms](http://lms.localhost:8000/lms) should now be available. The default credentials are:
- Username: Administrator
- Password: admin

### Local

To setup the repository locally follow the steps mentioned below:

1. Install bench and setup a `frappe-bench` directory by following the [Installation Steps](https://frappeframework.com/docs/user/en/installation)
1. Start the server by running
	```sh
	$ bench start
	```
1. In a separate terminal window, run the following commands.
	```sh
	$ bench new-site learning.test
 	$ bench --site learning.test add-to-hosts
 	$ bench get-app https://github.com/frappe/payments
 	$ bench get-app https://github.com/frappe/lms
 	$ bench --site learning.test install-app lms
 	
	```
1. Now open the URL `http://learning.test:8000/lms` in your browser, you should see the app running

## Learn and connect

- [Telegram Public Group](https://t.me/frappelms)
- [Discuss Forum](https://discuss.frappe.io/c/lms/70)
- [Documentation](https://docs.frappe.io/learning)
- [YouTube](https://www.youtube.com/channel/UCn3bV5kx77HsVwtnlCeEi_A)

<br>
<br>
<div align="center" style="padding-top: 0.75rem;">
	<a href="https://frappe.io" target="_blank">
		<picture>
			<source media="(prefers-color-scheme: dark)" srcset="https://frappe.io/files/Frappe-white.png">
			<img src="https://frappe.io/files/Frappe-black.png" alt="Frappe Technologies" height="28"/>
		</picture>
	</a>
</div>
