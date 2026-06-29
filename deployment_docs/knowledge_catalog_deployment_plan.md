# Knowledge Catalog Deployment Plan

This guide breaks down the deployment of the Knowledge Catalog WebApp into manageable, step-by-step phases based on the provided deployment guide. I will act as your advisor and checker as you execute these steps. 

## Phase 1: Prerequisites & IAM Setup
Before we start deploying, ensure you have the following ready:
1. **GCP Project**: A dedicated project with billing enabled.
2. **Permissions**: You need Cloud Shell/SDK access, Cloud Run API access, Dataplex API access, and **Cloud Resource Manager API** enabled.
3. **End-User IAM Roles**: Users accessing the catalog will need:
   - `roles/viewer` (GCP Viewer)
   - `roles/dataplex.viewer` (Dataplex Viewer)
   - `roles/dataplex.catalogViewer` (Dataplex Catalog Viewer)
   - `bigquery.tables.get` permission (for BigQuery metadata)
4. **Service Account Permissions**: The default Compute Engine Service Account requires the following permissions for Cloud Build and Artifact Registry to function properly (especially in restricted environments):
   - `roles/storage.admin`
   - `roles/artifactregistry.writer`

## Phase 2: Create OAuth Credentials
The WebApp requires secure Google Sign-In (OAuth 2.0).
1. Navigate to **Google Auth Platform -> Clients** in the GCP Console.
2. Click **+ Create client**.
3. **Application type**: Select `Web application`.
4. **Name**: Provide a name (e.g., `dataplex-business-ui-client`).
5. **Authorized JavaScript origins**: Add `http://localhost:5173` (we will update this later).
6. **Authorized redirect URIs**: Add `http://localhost:5173/auth/google/callback` (or `/auth/login/callback` based on the guide).
7. Click **Create** and **save the Client ID and Client Secret** securely. You will need them for deployment.

## Phase 3: Environment Setup
We will run commands in GCP Cloud Shell.
1. Open **Cloud Shell** from the top right of the GCP Console.
2. **Authenticate**:
   ```bash
   gcloud auth login
   ```
3. **Set your Project**:
   ```bash
   gcloud config set project YOUR_PROJECT_ID
   ```
4. **Enable Required APIs**:
   ```bash
   gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com
   ```

## Phase 4: Clone & Configure
1. **Clone the repository**:
   ```bash
   git clone https://github.com/GoogleCloudPlatform/dataplex-business-user-interface
   ```
2. **Navigate to the directory**:
   ```bash
   cd dataplex-business-user-interface
   ```
   *(Note: The directory name might vary slightly based on the clone URL; adjust if needed).*
3. **Configure UI Settings (Optional)**:
   If you want to use the "Browse by Aspects" functionality, edit `backend/configData.json` using `vi` or Cloud Shell Editor to include your Dataplex Aspect definitions (Project Number, Location, Aspect Type ID, and fields).

## Phase 5: Build the Docker Image
1. **Create an Artifact Registry Repository** (replace `[REPO_NAME]` with your desired name, e.g., `dataplex-ui-repo`):
   ```bash
   gcloud artifacts repositories create [REPO_NAME] \
     --repository-format=docker \
     --location=us-central1 \
     --description="Docker repository for dataplex-business-ui project"
   ```
2. **Build and push the Docker image**:
   Replace placeholders with your Project ID, Repo Name, and App Name.
   ```bash
   gcloud builds submit . \
     --tag us-central1-docker.pkg.dev/[PROJECT_ID]/[REPO_NAME]/[APP_NAME]:latest
   ```

## Phase 6: Final Deployment to Cloud Run
Deploy the container to Cloud Run, injecting all necessary environment variables.
Run the following command (replace all bracketed values with your specific details):
```bash
gcloud run deploy [SERVICE_NAME] \
  --image us-central1-docker.pkg.dev/[PROJECT_ID]/[REPO_NAME]/[APP_NAME]:latest \
  --platform managed --region us-central1 \
  --allow-unauthenticated --port 8080 \
  --set-env-vars VITE_API_URL="/api" \
  --set-env-vars VITE_API_VERSION="v1" \
  --set-env-vars VITE_ADMIN_EMAIL="[ADMIN_EMAIL_ID]" \
  --set-env-vars VITE_GOOGLE_PROJECT_ID="[PROJECT_ID]" \
  --set-env-vars VITE_GOOGLE_CLIENT_ID="[CLIENT_ID]" \
  --set-env-vars VITE_GOOGLE_REDIRECT_URI="/auth/google/callback" \
  --set-env-vars GOOGLE_CLOUD_PROJECT_ID="[PROJECT_ID]" \
  --set-env-vars GCP_LOCATION="global" \
  --set-env-vars GCP_REGION="global" \
  --set-env-vars VITE_GOOGLE_CLIENT_SECRET="[CLIENT_SECRET]"
```

## Phase 7: Application Access & Networking (Important)
Because your Google Cloud Organization blocks making Cloud Run services fully public (`Domain Restricted Sharing` policy), end-users cannot access the raw `.run.app` URL directly without IAM tokens.

**Option A: Local / Development Access (Using Proxy)**
For testing and administrative access, you must run the Cloud Run Proxy in your terminal. This securely authenticates you using your GCP identity:
```bash
gcloud run services proxy knowledge-catalog-ui --port=8080 --region=us-central1
```
*Note: This command must be kept running in your terminal window as long as you are using the app on `http://localhost:8080`. If you close the terminal, the app will stop working.* 

**Option B: Production Access (For End Users)**
To make this application permanently accessible to your business users without requiring them to run terminal commands, you have two architectural choices:
1. **Setup Identity-Aware Proxy (IAP) & Load Balancer**: Create a Global External HTTP(S) Load Balancer in front of Cloud Run and enable IAP. This is the Google Cloud standard for securing internal web apps. It requires setting up a domain name and SSL certificate.
2. **Exempt the Project from Org Policy**: Ask your GCP Organization Admin to exempt this specific project from the `iam.allowedPolicyMemberDomains` constraint. This allows you to run `gcloud run services add-iam-policy-binding --member=allUsers --role=roles/run.invoker`, making the app publicly reachable (the app's own Google OAuth will still secure it).
