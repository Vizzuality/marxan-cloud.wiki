A test API instance is running on a Vizzuality GCP compute instance. This is a temporary test instance - we will set this up properly on Azure.

The instance is accessible [here](http://35.184.218.226:3030/) and is part of the Skydipper Gcloud project. For access you should contact project colleagues.

The test API instance's source is in `~ecornejo/Projects/marxan-cloud` and we run it via docker compose (`make start` from the project root) .

The API service's port is exposed through the compute instance's firewall.

To access from command-line:
```bash
gcloud compute ssh ecornejo-machine-dont-delete --zone us-central1-a --project "skydipper-196010"

# The project runs as a specific user
sudo su - enrique_cornejo

# We keep a tmux session open with the docker-compose client that is used to run this project
# List tmux sessions - if they aren't named you may need to attach to one and check if it's the right one
tmux ls

# Attach to a tmux session
tmux attach-session -t <session name/id> -d

# Detach session with Ctrl + b, then d.
```

In order to deploy, use `git pull` to pull the latest changes.