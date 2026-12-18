# sirjenkins-ci

Jenkins Job DSL and Groovy scripts that scan a GitHub user's repos for a sirjenkins config file, then create a folder and per-branch build jobs for each match (read from JJB-style YAML), plus semantically versioned Docker image builds from inline Dockerfiles in containers.yml.
