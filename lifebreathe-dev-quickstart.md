---
tags:
  - guide
  - ks-computing
  - project
  - lifebreathe
  - nodejs
  - react
  - javascript
---

For quickstart of the lifebreathe dev project run the following commands:

start the backend:
```
cd /z/profiles/roger/Desktop/dev/lifebreathe-api
code .
npm start
```


start the frontend:
```
cd /z/profiles/roger/Desktop/dev/lifebreathe-configurator
code .
npm run dev
```

wait until you see the following output from the frontend:
```
$ npm run dev

> lifebreathe_configurator@0.1.0 dev
> next dev

   ▲ Next.js 15.2.4
   - Local:        http://localhost:3000
   - Network:      http://192.168.60.106:3000
   - Environments: .env.local, .env

 ✓ Starting...
 ✓ Ready in 8.9s
 ○ Compiling / ...
 ✓ Compiled / in 8.5s (901 modules)
 GET / 200 in 8967ms
 ✓ Compiled in 1408ms (434 modules)
```

then just open 
`http://localhost:3000`

Modifying the config:
to modify the config while where much of the static configured data is set, you just need to modify the json file in the master branch here:
http://gitea.kscomputing.local:3000/KS_Dev_Team/semaphore-repo/src/branch/main/index.json

## Related

- [[software-development/mern-postgresql-mastery|MERN + PostgreSQL Mastery]]
- [[ks-computing/k-and-s-computing-development-guide|K&S Computing Development Guide]]
- [[ks-computing/powershell-development-guide|PowerShell Development Guide]]
