Welcome to the redis-windows wiki!

# Here's how I try:


C:\redis>redis-server.exe --service-install
[8124] 03 Feb 23:58:14.573 # HandleServiceCommands: system error caught. error c
ode=1073, message = CreateService failed: unknown error


C:\redis>redis-server --service-install redis.windows.conf --loglevel verbose
[10848] 04 Feb 00:00:40.508 # HandleServiceCommands: system error caught. error
code=1073, message = CreateService failed: unknown error


C:\redis>redis-server --service-install -–service-name redisService1 –port 100
01
Failed to open the .conf file: 10001 CWD=C:\redis

C:\redis>redis-server --service-install redis.windows.conf -–service-name redis
Service1 –port 10001
Failed to open the .conf file: 10001 CWD=C:\redis

C:\redis>redis-server --service-install redis.windows.conf -–service-name redis
Service1 –port 10001
Failed to open the .conf file: 10001 CWD=C:\redis

C:\redis>redis-server --service-install C:\redis\redis.windows.conf -–service-n
ame redisService1 –port 10001
Failed to open the .conf file: 10001 CWD=C:\redis

C:\redis>redis-server --service-install C:\redis\redis.windows.conf -–service-n
ame redisService1 –port 10001
Failed to open the .conf file: 10001 CWD=C:\redis

C:\redis>redis-server --service-install redis.windows.conf -–service-name redis
Service1 –port 10001
Failed to open the .conf file: 10001 CWD=C:\redis

C:\redis>
C:\redis>redis-server --service-install redis.windows.conf -–service-name redis
Service1 –port 10001
Failed to open the .conf file: 10001 CWD=C:\redis

C:\redis>redis-server --service-install redis.windows.conf --loglevel verbose
[11572] 04 Feb 00:03:34.847 # HandleServiceCommands: system error caught. error
code=1073, message = CreateService failed: unknown error


C:\redis>redis-server --service-install redis.windows.conf --loglevel verbose --
service-name redisService
[7484] 04 Feb 00:03:53.610 # Granting read/write access to 'NT AUTHORITY\Network
Service' on: "C:\redis" "C:\redis\"
[7484] 04 Feb 00:03:53.612 # Redis successfully installed as a service.