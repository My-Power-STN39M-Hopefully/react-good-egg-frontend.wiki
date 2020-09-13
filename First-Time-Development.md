In your project root create a `.env.local` file:
```
REACT_APP_IS_LOCAL=true
REACT_APP_RUN_LOCAL_CONNECT_DEV=false
REACT_APP_DEV_ENDPOINT=http://ec2-18-224-153-210.us-east-2.compute.amazonaws.com:8000
```
Setting REACT_APP_RUN_LOCAL_CONNECT_DEV to true will allow you to make requests to the dev env. Not putting REACT_APP_IS_LOCAL to false will cause the requests to fail.