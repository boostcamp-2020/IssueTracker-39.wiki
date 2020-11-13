```bash
#/bin/bash
REPO=/home/earlyhail/issuetracker
APP=IssueTracker-39
BEBUILD=$1
FEBUILD=$2

cd $REPO/$APP/

echo "> Git Pull"
git pull

cd $REPO/$APP/frontEnd
if [ "$FEBUILD" == "true" ]
then
	echo "> Install FE Package"
	npm i
else
	echo "> Skip FE Package Install"
fi

echo "> run Webpack"
npx webpack

cd $REPO/$APP/backEnd
if [ "$BEBUILD" == "true" ]
then
	echo "> Install BE Package"
	npm i
else
	echo "> Skip BE Package Install"
fi

echo "> copy .env"
cp $REPO/.env $REPO/$APP/backEnd/.env

echo "> Kill Running App"
pm2 delete $APP

echo "> Start new App"
pm2 start npm --name $APP -- start
```