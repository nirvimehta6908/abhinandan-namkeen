# Abhinandan Namkeen: setup

You need a Google Cloud project with billing enabled, the gcloud CLI and Node 22.

1. In Firebase Console, add Firebase to the project. Enable Authentication > Email/Password and turn OFF user sign-up (Authentication > Settings > User actions). Add the owner as a user. Register a web app and note its apiKey and authDomain (these are public values).
2. Run (replace PROJECT and BUCKET with your own names):

```
gcloud config set project PROJECT
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com firestore.googleapis.com
gcloud firestore databases create --location=asia-south1
gcloud storage buckets create gs://BUCKET --location=asia-south1 --uniform-bucket-level-access
gcloud storage buckets add-iam-policy-binding gs://BUCKET --member=allUsers --role=roles/storage.objectViewer
gcloud iam service-accounts create shop
for R in datastore.user firebaseauth.viewer; do gcloud projects add-iam-policy-binding PROJECT --member=serviceAccount:shop@PROJECT.iam.gserviceaccount.com --role=roles/$R; done
gcloud storage buckets add-iam-policy-binding gs://BUCKET --member=serviceAccount:shop@PROJECT.iam.gserviceaccount.com --role=roles/storage.objectAdmin
gcloud run deploy namkeen --source . --region asia-south1 --allow-unauthenticated --service-account shop@PROJECT.iam.gserviceaccount.com --set-env-vars GOOGLE_CLOUD_PROJECT=PROJECT,BUCKET=BUCKET,FIREBASE_API_KEY=KEY,FIREBASE_AUTH_DOMAIN=PROJECT.firebaseapp.com
```

3. Make the owner an admin and add sample products:

```
gcloud auth application-default login
npm install
GOOGLE_CLOUD_PROJECT=PROJECT node setup.js owner@example.com
```

4. The deploy command prints the public URL. The dashboard is at URL/admin.
5. In Firestore rules, deny all direct access (`allow read, write: if false;`). The server still works.
6. Sample products start as unavailable. Set real prices and stock, then tick Available.

Logs appear in Cloud Logging automatically.
