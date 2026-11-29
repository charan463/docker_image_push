# Jenkins Pipeline Setup for GitHub Integration

## Prerequisites

1. Jenkins server with these plugins installed:
   - GitHub Plugin
   - GitHub Branch Source Plugin
   - Docker Pipeline Plugin
   - Credentials Plugin

## Step 1: Configure Jenkins Credentials

In Jenkins, go to **Manage Jenkins > Credentials > System > Global credentials**:

1. **Docker Registry URL** (ID: `docker-registry-url`)
   - Kind: Secret text
   - Value: Your registry URL (e.g., `docker.io/username` or `ghcr.io/username`)

2. **Docker Registry Credentials** (ID: `docker-registry-credentials`)
   - Kind: Username with password
   - Username: Your registry username
   - Password: Your registry password/token

3. **GitHub Credentials** (ID: `github-credentials`)
   - Kind: Username with password
   - Username: Your GitHub username
   - Password: Personal Access Token (with `repo` and `admin:repo_hook` scopes)

## Step 2: Configure GitHub Server in Jenkins

1. Go to **Manage Jenkins > Configure System**
2. Find **GitHub** section
3. Click **Add GitHub Server**:
   - Name: `github`
   - API URL: `https://api.github.com`
   - Credentials: Select your GitHub credentials
4. Check **Manage hooks**
5. Click **Test connection** to verify

## Step 3: Create Jenkins Pipeline Job

1. Click **New Item**
2. Enter job name and select **Pipeline**
3. Configure:
   - **GitHub project**: Check and enter your repo URL
     - Example: `https://github.com/username/repo-name/`
   - **Build Triggers**: Check **GitHub hook trigger for GITScm polling**
   - **Pipeline Definition**: Pipeline script from SCM
   - **SCM**: Git
   - **Repository URL**: `https://github.com/username/repo-name.git`
   - **Credentials**: Select your GitHub credentials
   - **Branch**: `*/main` or `*/master`
   - **Script Path**: `Jenkinsfile`
4. Click **Save**

## Step 4: Configure GitHub Webhook

### Option A: Automatic (if "Manage hooks" is enabled)
Jenkins will automatically create the webhook when you save the job.

### Option B: Manual
1. Go to your GitHub repository
2. Navigate to **Settings > Webhooks**
3. Click **Add webhook**:
   - **Payload URL**: `http://JENKINS_URL/github-webhook/`
   - **Content type**: `application/json`
   - **Secret**: (Optional) Add for security
   - **Events**: Select:
     - ✅ Just the push event
     - Or choose "Let me select individual events" and pick:
       - ✅ Pushes
       - ✅ Pull requests
4. Click **Add webhook**

## Step 5: Test the Integration

1. Make a small commit to your repository
2. Push to GitHub
3. Jenkins should automatically start the build
4. Check GitHub webhook delivery in **Settings > Webhooks > Recent Deliveries**

## Using GitHub Container Registry (ghcr.io)

To push to GitHub's container registry:

1. Create a Personal Access Token with `write:packages` scope
2. Update credentials:
   - `docker-registry-url`: `ghcr.io/your-username`
   - `docker-registry-credentials`: GitHub username + PAT

## Customization

### Change Image Name
Edit `IMAGE_NAME` in the Jenkinsfile environment section.

### Branch-specific Triggers
```groovy
triggers {
    githubPush()
}
when {
    branch 'main'
}
```

### Add Tests Stage
```groovy
stage('Test') {
    steps {
        sh 'npm test'
    }
}
```

### Pull Request Builds
For PR builds, use a **Multibranch Pipeline** instead:
1. Create **New Item > Multibranch Pipeline**
2. Add GitHub source with your repo
3. Jenkins will auto-discover branches and PRs

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Webhook not triggering | Check GitHub webhook deliveries for errors, ensure Jenkins URL is publicly accessible |
| 403 on webhook | Ensure CSRF protection allows `/github-webhook/` or configure crumb issuer |
| Docker permission denied | Add Jenkins user to docker group: `sudo usermod -aG docker jenkins` |
| Credentials not found | Verify credential IDs match exactly in Jenkinsfile |
| Hook not auto-created | Ensure PAT has `admin:repo_hook` scope |

## Security Notes

- Use HTTPS for Jenkins if publicly accessible
- Consider using GitHub App authentication for better security
- Restrict webhook to specific IPs (GitHub's webhook IPs)
