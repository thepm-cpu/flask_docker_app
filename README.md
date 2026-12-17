# Flask Guestbook

A guestbook web app: visitors leave messages, and an admin can delete them. Every push to `master` publishes a new Docker image and tells Render to redeploy.

**Built with:** Flask, SQLite, Docker, GitHub Actions, Render

## Features

- Leave a name and a message
- See all messages, newest first
- Admin login to delete messages

## Run it

```bash
docker build -t flask-guestbook .
docker run -p 5000:5000 flask-guestbook
```

Then open `http://localhost:5000`.

## Pipeline

| Workflow | Does |
|---|---|
| [`docker-build.yml`](.github/workflows/docker-build.yml) | Builds the image and pushes it to Docker Hub |
| [`deploy.yml`](.github/workflows/deploy.yml) | Calls a Render deploy hook |

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| Home page gave a 404 on Render | Routes were defined after the app had started | Moved them above the start line |
| Messages were blank | The page asked for `msg.message`, but the field is `msg.content` | Used the right name |
| Database failed on Render | The app couldn't write to its folder | Moved the database to `/tmp` |
| Deploys never started | The workflow watched `main`, but the branch is `master` | Corrected the branch name |

## Known limits

This is a learning project, not ready for real users.

- The admin login and session key are written in the code. They should be secrets.
- Messages are in `/tmp`, so they are lost when the server restarts.
- It runs Flask's development server with debug mode on.

---

Built by **Chibuzor Ossai**, DevOps and cloud engineer · [chibuzorossai.top](https://chibuzorossai.top) · [LinkedIn](https://www.linkedin.com/in/ossai-chibuzor-0859451ba) · ossaichibuzoralex@gmail.com
