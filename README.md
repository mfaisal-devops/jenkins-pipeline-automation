# Jenkins Pipeline Automation: Dev, Test, Prod, DR

Four chained Jenkins freestyle jobs on AWS EC2 that run automatically every minute.

## Architecture
![Architecture](architecture.png)

## What I built
1. Launched an Ubuntu EC2 server (30 GB) with a key pair and a security group (SSH 22, Jenkins 8080).
2. Installed Java, then Jenkins from the official documentation.
3. Unlocked Jenkins with the initial admin password and installed the suggested plugins.
4. Created four freestyle jobs: Dev, Test, Prod and DR, each with an Execute shell step (`ls`).
5. Chained the jobs with Post-build Actions: Build other projects (Dev, Test, Prod, DR).
6. Added a periodic trigger on Dev with the schedule `* * * * *`, so the chain runs every minute.

## Pipeline flow
| Job | Build step | Triggered by |
|-----|-----------|--------------|
| Dev | shell: ls | Timer, every minute |
| Test | shell: ls | Dev (upstream) |
| Prod | shell: ls | Test |
| DR | shell: ls | Prod |

## Key commands
```bash
sudo -i
apt-get update
java --version
systemctl status jenkins
```

## Screenshots
(Add: dashboard with the four jobs, Dev trigger settings, Post-build action settings, a build history.)

## Files in this repo
- `Jenkinsfile` and `scripts/build.sh`: a pipeline-as-code version I created for practice (not used by the freestyle jobs above).

## What I learned
In real projects Jenkins is mainly used for CI. CD is usually done with tools like Ansible or Docker.

## Next steps
- Replace `ls` with real build and test steps
- Run the pipeline from a Jenkinsfile in GitHub
- Add deployment with Docker or Ansible
