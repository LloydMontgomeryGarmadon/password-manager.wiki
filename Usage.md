### Usage
```
python main.py -h
usage: main.py [-h] [-s NAME] [-u URL] [-e EMAIL] [-l LOGIN] [--length LENGTH] [-c] option

Description

positional arguments:
  option                (a)dd / (e)xtract / (g)enerate

optional arguments:
  -h, --help            show this help message and exit
  -s NAME, --name NAME  Site name
  -u URL, --url URL     Site URL
  -e EMAIL, --email EMAIL
                        Email
  -l LOGIN, --login LOGIN
                        Username
  --length LENGTH       Length of the password to generate
  -c, --copy            Copy password to clipboard
```


### Add entry
```
python main.py add -s mysite -u mysite.com -e hello@email.com -l myusername
```
### Retrieve entry
```
python main.py extract
```
The above command retrieves all the entries
```
python main.py e -s mysite
```
The above command retrieves all the entries whose site name is "mysite"
```
python main.py e -s mysite -l myusername
```
The above command retrieves the entry whose site name is "mysite" and username is "myusername"
```
python main.py e -s mysite -l myusername --copy
```
The above command copies the password of the site "mysite" and username "myusername" into the clipboard
### Generate Password
```
python main.py g --length 15
```
The above command generates a password of length 15 and copies to clipboard