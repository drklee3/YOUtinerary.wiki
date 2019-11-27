## API

The API is deployed with Docker.  You will obviously need to have [Docker](https://www.docker.com/) installed.  If you are deploying this for public use, these commands should be on a publicly accessible server (e.g. [Vultr](https://www.vultr.com/), [DigitalOcean](https://www.digitalocean.com/), [Linode](https://www.linode.com/)) .

1. [Authenticate to GitHub Packages with Docker](https://help.github.com/en/github/managing-packages-with-github-packages/configuring-docker-for-use-with-github-packages#authenticating-to-github-packages)

   ```bash
   docker login docker.pkg.github.com -u USERNAME -p TOKEN
   ```

2. Pull the [Docker image](https://github.com/drklee3/YOUtinerary/packages/61796) from GitHub

3. Run the image

   ```bash
   docker run -e interface=0.0.0.0 -e GOOGLE_API_KEY=key_here -p 80:3000 --expose 3000 [image id]
   ```