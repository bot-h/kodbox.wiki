# Commands will be used

```shell
mkdir -p kodwork && cd kodwork

wget https://static.kodcloud.com/update/download/kodbox.1.19.zip
unzip kodbox.1.19.zip -d kodbox.1.19

git clone https://github.com/pliplive/kodbox src
cd src
```

```shell
git config --local user.name "pliplive"
git config --local user.email "initc@outlook.com"

rm -rf * && cp -ap ../kodbox.1.19/* .

git add * && git status
git commit -m "1.19" && git tag -a 1.19 -m "1.19"

git push origin master --tags

```