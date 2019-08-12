### Run with Angular
```
$ng test --code-coverage=true --watch=false --browsers=ChromeHeadless
$ng build
```
### Fake API Server
```
$npm install -g json-server
$mkdir api-server
$touch api-server/api.json
$json-server --watch api-server/api.json
http://localhost:3000/api1
```

### Develop service
Add HTTP Module in app.module.ts

### Create RestAPIService
```
$ng g s shared/rest-api
```

### Create message model
```
ng g cl shared/Message
```