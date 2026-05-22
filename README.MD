# This is a demo for running microsoft agent locally

## First, prepare the azure enviroment
Download the azure CLI
```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

Use the CLI to login with device-code, the console will give you a code and you need to input into the azure on the website page
```bash
az login --use-device-code
```

## Second, choose the model and input the endpoint
You need to arrange a model inside the projectt of the Resource Group, notice the endpoint here is the endpoint for the project instead of the model's Target URL. 

If everything is working fine, it should be like
![Response in console](images/run.png)

