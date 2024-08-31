Environment Variable

```
    environment {
        VAULT_ADDR = "http://0.0.0.0:8200"
        VAULT_USERNAME = "hemanth"
        VAULT_PASSWORD="hemanthbitra"
        SOURCE_BRANCH_NAME = "${params.SOURCE_BRANCH_NAME}"
        RELEASE_BRANCH_NAME = "${params.RELEASE_BRANCH_NAME}"
        GITHUB_SOURCE_URL = "${params.GITHUB_SOURCE_URL}"
        ANSIBLE_PLAYBOOK = 'deploy.playbook'
    }

```