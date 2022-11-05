# Introduction
- There are a couple of steps to be taken to use our PoC. 
- For best experience make sure you have git and Node v16.x installed

## Clone Repo and Install Dependencies
Clone Repo
```
git clone https://github.com/team-s0l1d1ty/Project-S0l1d1ty.git
```

Install Dependencies
```
cd Project-S0l1d1ty
npm install -g ts-node
npm install
```
## Generate DID and Credentials
Generate Full DID to be used as Attester
```
npx ts-node generateDid_Attester.ts
```

## Running Attester and Claimer Service
Navigate to `/Webserver` folder 
```
npx ts-node Backend/server.ts
```

## Running Demo Service
Navigate to `/ServiceServer` folder
```
npx ts-node Backend/server.ts
```


