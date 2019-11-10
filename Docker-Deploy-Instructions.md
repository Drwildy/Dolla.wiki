I'm not saying this is good

Step 1:
Open a git bash window in the DollaWeb/ folder

Step 2:
docker build -t geordid/dollaweb .

Step 3:
docker push geordid/dollaweb

Step 4:
Get on dat good good server

Step 5:
docker pull geordid/dollaweb

Step 6:
docker create -it -p 80:80 geordid/dollaweb
(this will spit out a container id)

Step 7
docker start <container id from above...you might get away with just typing the first bit of it idk>

Step 8
Should be running :)