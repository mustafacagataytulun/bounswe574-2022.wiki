This a step by step guide to configure ColearnApp for local development. Please notice that this guide assumes that the developer knows some of the foundational knowledge required when building a Django application, such as using terminal, using Git SCM or creating a PostgreSQL database. Moreover, the steps assume a Debian/Ubuntu system, so you might need to modify some of the commands according to your system (i.e. you may need to use `python` instead of `python3` unlike described in this guide.).

## Clone the Repository
Clone the repository to some place suitable on your computer. You can use integrated wizards in IDEs such as Visual Studio Code or related `git` command directly from the terminal.

```bash
git clone https://github.com/mustafacagataytulun/bounswe574-2022.git
```

## Install Virtual Environment Support on Debian/Ubuntu
Ensure that virtual environment support is installed if you are using a Debian/Ubuntu system. You can use this command on a terminal:

```bash
sudo apt install python3.10-venv
```

## Create Virtual Environment
First of all, on a terminal window, navigate to the `colearnapp` folder inside the repository you have just cloned. After that, create a virtual environment using this command:

```bash
python3 -m venv venv
```

Next, you should activate the newly created virtual environment:

```bash
source venv/bin/activate
```

Please notice that from now on, there should be a `(venv)` indicator in the terminal which indicates that you are working in the virtual environment named as `venv`.

From now on, please make sure that you work in this virtual environment when developing ColearnApp.

## Install Dependencies
Installing development dependencies is easy. Use this command:

```bash
pip install -r requirements.txt
```

## Generate Secret Key
Django requires a secret key to operate. For security purposes, this key is not included in repository. Every developer should create his/her own secret key.

First, generate the secret key with this command on the terminal:

```bash
python3 -c 'import random; print("".join([random.choice("abcdefghijklmnopqrstuvwxyz0123456789!@#%^&*(-_=+)") for i in range(50)]))'
```

This will print out a random string with a length of 50 characters.

Open the file `venv/bin/activate` under `colearnapp` folder. This file is auto-generated when you created the virtual environment and run when you activate the virtual environment. You can add environment variables in this file to use in ColearnApp.

Add this line to the end of the file:

```bash
export SECRET_KEY="changemechangemechangemechangemechangemechangemech"
```

Change the secret key value with the value you have just created.

## Configure Database
ColearnApp uses PostgreSQL as the database solution. You should have a working PostgreSQL database, preferably installed in your development computer. Add lines below to the end of the `venv/bin/activate` file after the declaration of secret key. Make necessary changes according to your database information.

```bash
export DB_NAME="colearnapp"
export DB_HOST="localhost"
export DB_PORT="5432"
export DB_USER="postgres"
export DB_PASSWORD="changeme"
```

Make sure that the database given in `DB_NAME` variable is created beforehand, because Django does not create the database automatically. Therefore, you will get an error Django complaining that the database does not exist if you do not create the database.

## Configure Email
ColearnApp requires an SMTP server for some functionality which requires sending emails to users. Any SMTP server can be used. For an easy solution, you can use GMail SMTP server for this purpose.

First of all, create an "App Password" according to this guide: https://support.google.com/mail/answer/185833?hl=en

When you create the App Password, the system will give you a 16 character random password. Copy that to somewhere.

Add the lines below at the end of `venv/bin/activate` file:

```bash
export EMAIL_HOST="smtp.gmail.com"
export EMAIL_HOST_USER="mustafatulun@gmail.com"
export EMAIL_HOST_PASSWORD="changeme"
```

You should change `EMAIL_HOST_USER` variable with your GMail address and `EMAIL_HOST_PASSWORD` with the password you have just generated. Note that **you must remove any spaces in the password (GMail gives the password to you in groups of 4 characters for easy reading).**

## Configure AWS
ColearnApp uses AWS S3 service to host static files such as cover images of colearning spaces. This functionality requires AWS credentials to be present. Add below lines at the end of `venv/bin/activate` file.

```bash
export AWS_ACCESS_KEY_ID="GetThisFromAnotherDeveloperOfThisProject"
export AWS_SECRET_ACCESS_KEY="GetThisFromAnotherDeveloperOfThisProject"
```

You can use your own AWS account for local development. Or, you can get a working credential from a fellow developer. Credentials are not given here due to security.

## Activate Virtual Environment
At this stage, the virtual environment should be already active. However, newly added environment variables inside the `venv/bin/activate` file do not get activated automatically. Hence, you should activate the virtual environment again. **Please make sure that any changes you made is saved.**

```bash
source venv/bin/activate
```

## Apply Migrations
Django makes use of the concept of migrations for database structure. Apply the migrations using this command:

```bash
python3 manage.py migrate
```

## Run the Application
At this point, the application should be ready to go. Use this command on the terminal:

```bash
python3 manage.py runserver
```

After that, you can open up a browser and navigate to http://localhost:8000/ URL. You should see the main page of ColearnApp. Now, you can register yourself to the application and use the application however you want.