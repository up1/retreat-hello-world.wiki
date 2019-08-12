## Deploy on Google Cloud Run
```
$docker image build -t gcr.io/gitlab-203909/back:1.0 .
$gcloud builds submit --tag gcr.io/gitlab-203909/back:1.0
$gcloud beta run deploy api1 --image gcr.io/gitlab-203909/back:1.0 --platform managed --region asia-northeast1 --allow-unauthenticated
```