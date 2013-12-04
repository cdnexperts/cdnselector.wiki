In a production environment it is recommended that you use a process manager such as [[forever|https://github.com/nodejitsu/forever]] or [[PM2|https://github.com/Unitech/pm2]] to start, monitor and stop the cdns-*.js services. 

To install forever:
```
sudo npm install -g forever
```

To start CDNS (assuming you want both the front-end and back-end running on this server):
```
forever start cdns-frontend.js
forever start cdns-backend.js
```

To monitor, use `forever list`:
```
info:    Forever processes running
data:        uid  command             script           forever pid   logfile                       uptime
data:    [0] lTyh /usr/local/bin/node cdns-frontend.js 73295   73296 /Users/tony/.forever/lTyh.log 0:0:0:38.36
data:    [1] P1ev /usr/local/bin/node cdns-backend.js  73303   73304 /Users/tony/.forever/P1ev.log 0:0:0:3.522
```

To stop, use `forever stopall`:
```
info:    Forever stopped processes:
data:        uid  command             script           forever pid   logfile                       uptime
data:    [0] lTyh /usr/local/bin/node cdns-frontend.js 73295   73296 /Users/tony/.forever/lTyh.log 0:0:4:5.725
data:    [1] P1ev /usr/local/bin/node cdns-backend.js  73303   73304 /Users/tony/.forever/P1ev.log 0:0:3:31.212
```