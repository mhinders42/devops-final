# devops-final

## How to build and run the Docker container

```bash
docker build -t url-shortener .
docker run -d --name url-shortener -p 3000:3000 \
  -e BASE_URL=http://localhost:3000 url-shortener
```

## How to configure the Ansible inventory and required collections


- `ansible_host`: external IP of the target VM
- `ansible_user`: the VM username
- `ansible_ssh_private_key_file`: path to the private key

In `deploy.yml`, set `repo_url` and `repo_branch` to this repository.

Install the required role and collection (both listed in `requirements.yml`):

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```

- Role: `geerlingguy.docker` 
- Collection: `community.docker` 

## How to execute the Ansible playbook

```bash
ansible -i inventory.ini webservers -m ping
ansible-playbook -i inventory.ini deploy.yml
```

## How to verify the deployed application using curl

```bash
curl -i http://localhost:3000/
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'
curl -i http://localhost:3000/<ID_FROM_TEST_2>
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' -d '{"url":"not-a-url"}'
```

Expected results: `200 OK` with the frontend HTML; `201 Created` with
`"existing": false`; `200 OK` with the same short URL and `"existing": true`;
`302 Found` with `Location: https://example.com/`; `400 Bad Request` with a JSON error.

## LLM usage

I used Claude. It helped me debug problems I ran into: SSH host key and public key errors and a Docker package conflict.
To verify the output, I ran the playbook twice and confirmed no failures and one container, checked
`docker ps`, and ran all five curl tests on the VM. 
